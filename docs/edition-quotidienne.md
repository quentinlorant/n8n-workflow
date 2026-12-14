# Édition quotidienne

Workflow principal du journal « Le Home-Dino » : chaque jour ouvré, il collecte les nouveaux articles d'IT-Connect, les fait analyser par Ollama et publie l'édition du jour.

## En bref

| | |
|---|---|
| Fichier | [`workflows/edition-quotidienne.json`](../workflows/edition-quotidienne.json) |
| Déclenchement | du lundi au vendredi à 7 h (`0 7 * * 1-5`), ou à la main |
| Entrée | `/veille/config/veille.json`, 7 flux RSS d'IT-Connect |
| Sortie | `/veille/public/editions/AAAA-MM-JJ.json`, `index.json`, images dans `/veille/public/images/` |
| Modèle | Ollama, `ministral-3:8b` (adresse et modèle lus dans la configuration) |
| Durée | quelques minutes, selon le nombre d'articles (environ 8 par jour) |

## Principe

```mermaid
flowchart TB
    T1["Chaque jour ouvré à 7 h"] --> CFG
    T2["Lancement manuel"] --> CFG
    CFG["Lire la configuration<br/>+ Configuration"] --> LF["Lister les flux"]
    LF --> RSS["Lire les flux RSS"]
    RSS --> EX["Extraire les articles<br/>4 derniers jours, sans doublon"]
    EX --> DD["Ignorer les articles<br/>déjà traités"]
    DD --> PG["Page de l'article"]
    PG --> TI["Texte et image<br/>nettoyage + demande Ollama"]
    TI --> AN["Analyse par Ollama"]
    AN --> LA["Lire l'analyse<br/>score = poids × intérêt"]
    LA --> SI{"Image disponible ?"}
    SI -- oui --> DL["Télécharger l'image"] --> EN["Enregistrer l'image"] --> RA["Remettre l'article"] --> RS
    SI -- non --> RS["Rassembler"]
    RS --> IDX["Lire l'index + Index"]
    IDX --> CO["Composer l'édition<br/>classement + demande d'édito"]
    CO --> ED["Rédiger l'édito"]
    ED --> FI["Finaliser l'édition"]
    FI --> CV["Convertir en JSON"] --> EF["Écrire les fichiers<br/>édition, puis index"]
```

1. **Configuration** : « Lire la configuration » ouvre `veille.json` et « Configuration » le transforme en données. Tous les nœuds suivants y lisent les flux, les poids des catégories, l'environnement de référence et l'adresse d'Ollama.
2. **Collecte** : « Lister les flux » crée un élément par flux, et « Lire les flux RSS » télécharge chacun d'eux.
3. **Tri** : « Extraire les articles » lit les balises `<item>` (titre, lien, date, extrait), décode les caractères spéciaux, garde les articles des 4 derniers jours et supprime les doublons entre rubriques.
4. **Dédoublonnage entre jours** : « Ignorer les articles déjà traités » écarte toute adresse déjà vue lors d'une exécution précédente. S'il ne reste aucun article, le workflow s'arrête ici, sans rien publier.
5. **Page complète** : « Page de l'article » télécharge la page de chaque article, une par une, avec une demi-seconde d'écart.
6. **Nettoyage** : « Texte et image » garde le contenu de la balise `<article>`. Il retire menus, encarts, scripts et lignes publicitaires (publicité, code promo, bon plan, newsletter, affiliation…), coupe le texte à 12 000 caractères et repère l'image de couverture (`og:image`). Il calcule aussi un identifiant stable à partir de l'adresse et prépare la demande pour Ollama.
7. **Analyse** : « Analyse par Ollama » envoie la demande à `/api/chat`, avec un schéma JSON qui impose la forme de la réponse.
8. **Notation** : « Lire l'analyse » vérifie la réponse et calcule le score (poids de la catégorie × intérêt). Il signale une faille critique quand un article Sécurité est noté 5.
9. **Images** : si l'article a une image, elle est téléchargée puis enregistrée sous `images/<identifiant>.<extension>`. En cas d'échec, l'article est publié sans image.
10. **Rassemblement** : « Rassembler » réunit les articles avec et sans image, puis « Lire l'index » et « Index » récupèrent la liste des éditions existantes.
11. **Composition** : « Composer l'édition » classe les articles par score, calcule le numéro de l'édition et prépare la demande d'édito à partir des 6 meilleurs articles.
12. **Édito** : « Rédiger l'édito » obtient de 3 à 4 phrases d'Ollama.
13. **Publication** : « Finaliser l'édition » produit l'édition et le nouvel index (14 derniers jours). « Convertir en JSON » et « Écrire les fichiers » les enregistrent, l'index en dernier.

## Consignes données à Ollama

**Analyse d'un article** (température 0,2) : Ollama reçoit la rubrique, le titre et le texte nettoyé, avec ces consignes :

- `resume` : 4 à 6 phrases claires, pour quelqu'un qui ne lira pas l'article (de quoi il s'agit, qui est concerné, pourquoi c'est important, ce qu'il faut faire). Ne rien inventer, ignorer toute publicité ou promotion.
- `categorie` : une seule parmi les catégories de la configuration.
- `interet` : note de 1 à 5 selon la grille ci-dessous.
- `justification` : une phrase qui explique la note.

| Intérêt | Définition |
|---|---|
| 5 : action requise | faille exploitée ou critique, ou mise à jour urgente, sur un produit de l'environnement de référence |
| 4 : majeur | nouveauté importante sur un outil de l'environnement (nouvelle version, changement cassant) |
| 3 : utile | information ou méthode directement applicable au travail ou au homelab |
| 2 : bon à savoir | actualité du domaine sans impact direct |
| 1 : marginal | intérêt faible pour un ingénieur système et réseau |

**Édito du jour** (température 0,4) : 3 à 4 phrases, sans titre ni liste. Il commence par le fait marquant, signale ce qu'il faut surveiller et dégage la tendance, en s'appuyant uniquement sur les articles fournis.

## Nœuds utilisés

| Nœud | Type | Rôle |
|---|---|---|
| Chaque jour ouvré à 7 h | Schedule Trigger | déclenchement planifié |
| Lancement manuel | Manual Trigger | exécution à la demande depuis l'éditeur |
| Lire la configuration, Configuration | Read/Write Files from Disk, Extract from File | lecture de `veille.json` |
| Lister les flux, Extraire les articles | Code | liste des flux, lecture du RSS |
| Lire les flux RSS, Page de l'article, Télécharger l'image | HTTP Request | téléchargements |
| Ignorer les articles déjà traités | Remove Duplicates | historique des adresses entre exécutions |
| Texte et image, Lire l'analyse, Remettre l'article | Code | nettoyage, notation, reprise des données |
| Analyse par Ollama, Rédiger l'édito | HTTP Request | appels à l'API d'Ollama |
| Image disponible ? | If | aiguillage selon la présence d'une image |
| Enregistrer l'image, Écrire les fichiers | Read/Write Files from Disk | écriture dans `/veille/public` |
| Rassembler | Merge | réunion des deux branches |
| Lire l'index, Index | Read/Write Files from Disk, Extract from File | éditions déjà publiées |
| Composer l'édition, Finaliser l'édition | Code | classement, numéro, index |
| Convertir en JSON | Convert to File | fichiers JSON à écrire |

## Choix techniques

- **Fenêtre de 4 jours et dédoublonnage persistant** : chaque édition contient exactement les articles parus depuis la précédente. L'édition du lundi reprend donc ceux du vendredi après-midi et du week-end, sans jamais republier un article.
- **Pas d'édition sans nouvel article** : si tout a déjà été traité, le workflow s'arrête avant d'écrire quoi que ce soit. L'édition existante n'est jamais écrasée par une édition vide.
- **Réponse au format imposé** : la catégorie est limitée à la liste de la configuration et l'intérêt à un entier de 1 à 5. Une réponse inattendue est ramenée à ces bornes.
- **Aucun échec bloquant** : les nœuds de téléchargement et d'appel à Ollama continuent en cas d'erreur. Un article non analysé est publié avec l'extrait du flux et la catégorie « Actu IT générale » ; une image introuvable est simplement absente.
- **Une requête à la fois vers Ollama** : la carte graphique traite les articles l'un après l'autre (réglage du serveur `OLLAMA_NUM_PARALLEL=1`).
- **Index écrit en dernier** : la page du journal ne pointe jamais vers une édition pas encore écrite.

## Configuration utilisée

| Clé de `veille.json` | Usage dans ce workflow |
|---|---|
| `flux` | flux RSS lus (source, rubrique, adresse) |
| `categories` | catégories proposées à Ollama et poids du score |
| `environnement` | produits de référence cités dans les consignes |
| `ollama.url`, `ollama.modele`, `ollama.contexte` | appel à l'API |
| `seuil_breve` | recopié dans l'édition pour la mise en page |
| `retention_jours` | éditions gardées dans l'index |

## Exploitation

- **Relancer l'édition du jour** : ouvrir le workflow et cliquer sur **Execute workflow**. Seuls les articles parus depuis la dernière exécution sont traités.
- **Retraiter tous les articles récents** (par exemple après un changement des consignes) : sur le nœud « Ignorer les articles déjà traités », passer temporairement l'opération sur *Clear Deduplication History*, l'exécuter une fois, puis revenir à l'opération d'origine.
- **Suivre une exécution** : onglet **Executions**. Un clic sur un nœud montre les données qu'il a reçues et produites.

## Dépannage

**L'exécution réussit mais aucune édition n'apparaît**
Aucun nouvel article depuis la dernière exécution : le nœud « Ignorer les articles déjà traités » ne laisse rien passer. Comportement normal.

**« Extraire les articles » ne produit rien**
Les flux sont vides ou bloqués : ouvrir « Lire les flux RSS » et vérifier le champ `xml` de chaque élément.

**Les résumés reprennent l'extrait du flux**
Ollama n'a pas répondu : regarder la sortie de « Analyse par Ollama » (champ `error`), puis l'état du service Ollama sur le serveur.

**`The file "/veille/…" is not writable`**
Le dossier n'est pas autorisé pour les nœuds de fichiers : voir la variable `N8N_RESTRICT_FILE_ACCESS_TO` dans homelab-project.

## Évolutions prévues

- Nouvelles sources : CERT-FR, avis des éditeurs, flux communautaires.
- Consigne explicite pour un texte brut, sans mise en forme Markdown.

# Édition du week-end

Synthèse de la semaine du journal « Le Home-Dino » : chaque samedi, elle rassemble les éditions du lundi au vendredi et y ajoute un édito de la semaine rédigé par Ollama. Elle reste affichée tout le week-end.

## En bref

| | |
|---|---|
| Fichier | [`workflows/edition-week-end.json`](../workflows/edition-week-end.json) |
| Déclenchement | le samedi à 7 h (`0 7 * * 6`), ou à la main |
| Entrée | `/veille/config/veille.json`, éditions quotidiennes des 6 derniers jours |
| Sortie | `/veille/public/editions/semaine-AAAA-MM-JJ.json`, `index.json` mis à jour |
| Modèle | Ollama, un seul appel (édito de la semaine) |
| Durée | moins d'une minute |

## Principe

```mermaid
flowchart TB
    T1["Chaque samedi à 7 h"] --> CFG
    T2["Lancement manuel"] --> CFG
    CFG["Lire la configuration<br/>+ Configuration"] --> IDX["Lire l'index + Index"]
    IDX --> SEM["Éditions de la semaine<br/>quotidiennes des 6 derniers jours"]
    SEM --> LE["Lire les éditions + Éditions"]
    LE --> CO["Composer le week-end<br/>failles, top 5, chiffres"]
    CO --> ED["Rédiger l'édito de la semaine"]
    ED --> FI["Finaliser le week-end"]
    FI --> CV["Convertir en JSON"] --> EF["Écrire les fichiers<br/>édition, puis index"]
```

1. **Configuration et index** : le workflow lit `veille.json`, puis la liste des éditions publiées.
2. **Sélection** : « Éditions de la semaine » retient les éditions quotidiennes des 6 derniers jours, soit du lundi au vendredi pour une exécution le samedi.
3. **Lecture** : « Lire les éditions » et « Éditions » ouvrent chacune de ces éditions.
4. **Composition** : « Composer le week-end » réunit tous les articles de la semaine et en tire :
   - les **failles critiques** (articles Sécurité notés 5), avec leur date ;
   - le **top 5**, c'est-à-dire les 5 meilleurs scores, toutes éditions confondues ;
   - les **chiffres** : nombre d'articles par catégorie, y compris les catégories sans article ;
   - la période couverte et le nombre d'éditions.
5. **Édito** : « Rédiger l'édito de la semaine » obtient d'Ollama un titre court et un texte de deux paragraphes.
6. **Publication** : « Finaliser le week-end » produit l'édition et le nouvel index, écrits par « Convertir en JSON » et « Écrire les fichiers », l'index en dernier.

## Consignes données à Ollama

Température 0,4. Ollama reçoit les failles critiques de la semaine et les 10 articles les mieux notés (titre, catégorie, résumé), et répond en JSON :

- `titre` : un titre court, moins de 10 mots ;
- `edito` : deux paragraphes séparés par une ligne vide. Le premier reprend les failles importantes de la semaine et ce qu'il faut appliquer, le second les faits marquants et les tendances.

Comme pour l'édition quotidienne, la consigne interdit d'inventer quoi que ce soit en dehors des articles fournis.

## Nœuds utilisés

| Nœud | Type | Rôle |
|---|---|---|
| Chaque samedi à 7 h | Schedule Trigger | déclenchement planifié |
| Lancement manuel | Manual Trigger | exécution à la demande |
| Lire la configuration, Configuration | Read/Write Files from Disk, Extract from File | lecture de `veille.json` |
| Lire l'index, Index | Read/Write Files from Disk, Extract from File | éditions publiées |
| Éditions de la semaine | Code | choix des éditions à résumer |
| Lire les éditions, Éditions | Read/Write Files from Disk, Extract from File | lecture des éditions de la semaine |
| Composer le week-end, Finaliser le week-end | Code | synthèse, index |
| Rédiger l'édito de la semaine | HTTP Request | appel à l'API d'Ollama |
| Convertir en JSON, Écrire les fichiers | Convert to File, Read/Write Files from Disk | écriture dans `/veille/public/editions` |

## Choix techniques

- **Aucune nouvelle collecte** : l'édition du week-end ne repart que des éditions déjà publiées. Elle est rapide, et cohérente avec ce qui a été lu dans la semaine.
- **Un identifiant à part** (`semaine-AAAA-MM-JJ`) : une exécution manuelle en semaine ne peut pas écraser l'édition quotidienne du même jour.
- **Placée en tête de l'index** : à date égale, l'édition du week-end passe avant l'édition quotidienne. C'est elle que la page et la notification de midi affichent le samedi et le dimanche.
- **Publiée même sans édito** : si Ollama ne répond pas, l'édition paraît avec les failles, le top 5 et les chiffres.

## Configuration utilisée

| Clé de `veille.json` | Usage dans ce workflow |
|---|---|
| `categories` | liste et poids des catégories pour « La semaine en chiffres » |
| `ollama.url`, `ollama.modele`, `ollama.contexte` | appel à l'API |
| `retention_jours` | éditions gardées dans l'index |

## Exploitation

- **Exécution manuelle** : possible à tout moment ; elle résume toujours les éditions quotidiennes des 6 derniers jours, quel que soit le jour où elle est lancée.
- **Supprimer une édition du week-end produite par erreur** : effacer le fichier `semaine-AAAA-MM-JJ.json` sur le serveur. L'entrée disparaît de l'index à la publication suivante, ou au bout de 14 jours.

## Dépannage

**L'édition du week-end est vide**
Aucune édition quotidienne dans les 6 derniers jours : vérifier les exécutions du workflow « édition quotidienne ».

**Pas d'édito de la semaine**
Ollama n'a pas répondu : regarder la sortie de « Rédiger l'édito de la semaine ».

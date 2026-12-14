# n8n-workflow

Workflows [n8n](https://n8n.io) de mon homelab. L'infrastructure (conteneur n8n, Ollama, page du journal, configuration) est décrite dans le dépôt [homelab-project](https://github.com/quentinlorant/homelab-project).

## Le Home-Dino : journal de veille

Chaque matin, n8n collecte les articles d'IT-Connect, les fait résumer et noter par un modèle de langage local (Ollama, sur le GPU du serveur), puis publie une édition que Homepage affiche comme un quotidien. Une seule notification arrive sur le téléphone, à midi.

```mermaid
flowchart LR
    CFG[("veille.json<br/>déposé par Ansible")]
    RSS["7 flux RSS<br/>IT-Connect"]

    subgraph QUO["Édition quotidienne · lun.–ven. 7 h"]
        direction TB
        F["Lire les flux<br/>et dédoublonner"]
        P["Page complète<br/>texte nettoyé + image"]
        A["Ollama<br/>résumé, catégorie, intérêt"]
        S["Score = poids × intérêt<br/>classement"]
        E["Ollama<br/>édito du jour"]
        F --> P --> A --> S --> E
    end

    WE["Édition du week-end<br/>sam. 7 h"]
    MIDI["Notification<br/>lun.–sam. 12 h"]
    PUB[("/veille/public<br/>éditions JSON + images")]
    NTFY["ntfy<br/>téléphone"]
    PAGE["journal.html<br/>Homepage"]

    CFG --> QUO & WE & MIDI
    RSS --> F
    E --> PUB
    PUB --> WE --> PUB
    PUB --> MIDI --> NTFY
    PUB --> PAGE
```

1. **Configuration** : chaque workflow commence par lire `/veille/config/veille.json`, déposé par Ansible (flux suivis, poids des catégories, environnement de référence, modèle Ollama, sujet ntfy). Les workflows ne contiennent aucun secret.
2. **Collecte** : les 7 flux « Actualités » d'IT-Connect sont lus ; un article publié dans plusieurs rubriques n'est gardé qu'une fois, et un article déjà traité un jour précédent est ignoré.
3. **Page complète** : le texte de l'article est extrait de la page, sans menus, encarts ni publicités ; l'image de couverture est copiée sur le serveur.
4. **Analyse** : Ollama renvoie un JSON au format imposé : résumé de 4 à 6 phrases, catégorie, intérêt de 1 à 5 et justification.
5. **Notation** : score = poids de la catégorie × intérêt (1 à 25). Un article Sécurité noté 5 est une faille critique.
6. **Publication** : l'édito du jour est rédigé, puis l'édition et l'index des éditions sont écrits dans `/veille/public/editions/`.
7. **Week-end** : le samedi, les éditions de la semaine sont rassemblées en une édition de synthèse (édito, failles critiques, top 5, chiffres).
8. **Notification** : à midi, un seul message ntfy annonce l'édition du jour.

## Workflows

| Workflow | Déclenchement | Rôle | Fiche détaillée |
|---|---|---|---|
| [`edition-quotidienne.json`](workflows/edition-quotidienne.json) | lundi au vendredi, 7 h | collecte, analyse, édition du jour | [docs/edition-quotidienne.md](docs/edition-quotidienne.md) |
| [`edition-week-end.json`](workflows/edition-week-end.json) | samedi, 7 h | synthèse de la semaine | [docs/edition-week-end.md](docs/edition-week-end.md) |
| [`notification-midi.json`](workflows/notification-midi.json) | lundi au samedi, 12 h | message ntfy si l'édition du jour existe | [docs/notification-midi.md](docs/notification-midi.md) |

Chaque fiche décrit l'enchaînement des nœuds, les consignes données à Ollama, les choix techniques, la configuration utilisée et le dépannage.

Chaque workflow a aussi un déclencheur manuel, pour un lancement à la demande depuis l'éditeur.

## Outils utilisés

| Outil | Rôle |
|---|---|
| **n8n** (édition Community, 2.x) | planification et enchaînement des traitements |
| **Ollama** (`ministral-3:8b`) | analyse et rédaction en français, en local |
| **IT-Connect** | source des articles |
| **ntfy** | notification sur le téléphone |

Nœuds n8n utilisés : *Schedule Trigger*, *HTTP Request* (flux, pages, images, API Ollama, ntfy), *Code* (lecture RSS, nettoyage, notation, composition), *Remove Duplicates* (historique entre exécutions), *If*, *Merge*, *Read/Write Files from Disk*, *Extract from File*, *Convert to File*.

## Format des données

`/veille/public/editions/index.json` liste les éditions des 14 derniers jours, la plus récente en premier. Chaque édition quotidienne (`AAAA-MM-JJ.json`) contient :

| Champ | Contenu |
|---|---|
| `numero`, `date` | numéro et date de l'édition |
| `edito` | édito du jour |
| `stats` | nombre d'articles et de failles critiques |
| `seuil_breve` | score au-dessous duquel un article s'affiche en brève |
| `articles[]` | `titre`, `url`, `source`, `rubrique`, `publie`, `image`, `resume`, `categorie`, `poids`, `interet`, `score`, `justification`, `faille_critique` |

L'édition du week-end (`semaine-AAAA-MM-JJ.json`) contient `titre`, `edito`, `failles[]`, `top5[]` et `chiffres[]`.

## Installation

Prérequis : le rôle `n8n` de homelab-project déployé (dossier `/veille` monté dans le conteneur et autorisé par `N8N_RESTRICT_FILE_ACCESS_TO`).

```bash
scp workflows/*.json homelab-project:/srv/containers/n8n/
ssh homelab-project 'for f in /srv/containers/n8n/*.json; do podman exec n8n n8n import:workflow --input=/home/node/.n8n/$(basename "$f"); done'
```

Dans l'interface de n8n, ouvrir chaque workflow et cliquer sur **Publish**. Pour une première édition sans attendre 7 h : ouvrir « édition quotidienne » et cliquer sur **Execute workflow**.

## Mise à jour

Après une modification dans l'éditeur, exporter les workflows et remplacer les fichiers du dossier `workflows/` :

```bash
ssh homelab-project 'podman exec n8n n8n export:workflow --all --pretty --output=/home/node/.n8n/exports/ --separate'
```

Avant publication, vérifier qu'aucun nœud ne contient de secret en clair : les secrets restent dans `veille.json`, hors de ce dépôt.

# Notification de midi

Envoie chaque jour à midi une seule notification ntfy sur le téléphone, pour annoncer l'édition du jour du journal « Le Home-Dino » et son nombre de failles critiques.

## En bref

| | |
|---|---|
| Fichier | [`workflows/notification-midi.json`](../workflows/notification-midi.json) |
| Déclenchement | du lundi au samedi à 12 h (`0 12 * * 1-6`), ou à la main |
| Entrée | `/veille/config/veille.json`, `/veille/public/editions/index.json` |
| Sortie | un message ntfy, priorité normale, qui ouvre le journal |
| Condition | une édition datée du jour existe |

## Principe

```mermaid
flowchart LR
    T1["Du lundi au samedi à midi"] --> CFG
    T2["Lancement manuel"] --> CFG
    CFG["Lire la configuration<br/>+ Configuration"] --> IDX["Lire l'index + Index"]
    IDX --> MSG{"Préparer le message<br/>édition du jour ?"}
    MSG -- oui --> ENV["Envoyer la notification<br/>ntfy"]
    MSG -- non --> FIN["aucun envoi"]
```

1. **Configuration et index** : le workflow lit `veille.json` (serveur et sujet ntfy, adresse du journal), puis la liste des éditions.
2. **Vérification** : « Préparer le message » prend l'édition la plus récente. Si elle n'est pas datée du jour, le workflow s'arrête sans rien envoyer.
3. **Message** : le texte dépend du type d'édition :
   - en semaine : « Veille du 14/12 prête : 8 articles, dont 2 failles critiques. » ;
   - le samedi : « Le résumé de la semaine est prêt : 34 articles, dont 3 failles critiques. » ;
   - sans faille critique, la fin de la phrase est omise.
4. **Envoi** : « Envoyer la notification » publie le message sur ntfy, au format JSON, avec un titre, une icône de journal et un lien qui ouvre la page du journal.

## Nœuds utilisés

| Nœud | Type | Rôle |
|---|---|---|
| Du lundi au samedi à midi | Schedule Trigger | déclenchement planifié |
| Lancement manuel | Manual Trigger | envoi de test |
| Lire la configuration, Configuration | Read/Write Files from Disk, Extract from File | lecture de `veille.json` |
| Lire l'index, Index | Read/Write Files from Disk, Extract from File | édition la plus récente |
| Préparer le message | Code | condition et texte |
| Envoyer la notification | HTTP Request | publication sur ntfy |

## Choix techniques

- **Une seule notification par jour, à midi** : rien à 7 h, au moment de la publication, et pas de message séparé par faille critique.
- **Priorité normale** (niveau 3 de ntfy) : pas de vibration renforcée.
- **Publication au format JSON** : le titre et le texte gardent leurs accents sans encodage particulier des en-têtes HTTP.
- **Sujet ntfy hors du dépôt** : il est lu dans `veille.json`, déposé par Ansible depuis ansible-vault. C'est le même sujet que les alertes de Gatus.
- **Pas de dimanche** : l'édition du week-end a déjà été annoncée le samedi.

## Configuration utilisée

| Clé de `veille.json` | Usage dans ce workflow |
|---|---|
| `ntfy.url`, `ntfy.sujet` | serveur et sujet de publication |
| `journal_url` | page ouverte par un appui sur la notification |

## Exploitation

**Envoi de test** : ouvrir le workflow et cliquer sur **Execute workflow**. La notification part seulement si une édition datée du jour existe.

## Dépannage

**Pas de notification à midi**
Aucune édition ce jour-là (voir l'édition quotidienne), ou sujet ntfy erroné : vérifier `ntfy.sujet` dans `veille.json` et la sortie de « Envoyer la notification ».

**Un appui sur la notification n'ouvre pas le journal**
Le téléphone n'est pas connecté à Tailscale, ou `journal_url` ne correspond pas à l'adresse du serveur.

# Politique de confidentialité — Brain Fellow

**Dernière mise à jour : 25 juin 2026**

Brain Fellow (l'« Extension ») est une extension Chrome interne développée par **Digitad** (collectif Intégral), agence numérique basée à Montréal, à destination exclusive de ses Conseillers Numériques (les « Utilisateurs »).

Cette politique décrit quelles données l'Extension collecte, comment elles sont utilisées, et où elles sont stockées.

## 1. Données collectées

L'Extension collecte uniquement les données nécessaires à son objectif unique : transmettre le contenu d'une réunion Fellow.app au webhook n8n privé de l'agence Digitad.

### Données saisies par l'Utilisateur
- **Nom et adresse email** du Conseiller Numérique (Utilisateur de l'Extension)
- **Clé API n8n** privée, fournie par l'équipe ops de Digitad

### Données extraites de la page Fellow active
- Titre, URL et date du meeting
- Transcript complet de la réunion
- Récap IA généré par Fellow (résumé, action items, décisions, sujets)
- Agenda du meeting
- Adresses email des participants présents au meeting
- Mood subjectif de la réunion (note 1-5 saisie par l'Utilisateur)

L'Extension ne collecte **aucune** donnée de santé, financière, de localisation, d'historique de navigation, ni de surveillance d'activité (clics, frappes, mouvements de souris).

## 2. Stockage local

Les données suivantes sont stockées **uniquement** dans `chrome.storage.local` sur le navigateur de l'Utilisateur, et ne sont transmises à aucun service tiers :
- Nom et email du Conseiller
- Clé API n8n
- Cache de la liste des clients Digitad (durée 24 h)

Ces données peuvent être supprimées à tout moment via :
- Le bouton **« Effacer »** dans la section ⚙️ Auth de l'Extension
- La désinstallation de l'Extension depuis `chrome://extensions`

## 3. Transmission au serveur

Lorsque l'Utilisateur clique sur le bouton **« Envoyer à n8n »**, l'Extension envoie un payload JSON contenant les données du meeting (voir section 1) au **webhook n8n privé de Digitad** uniquement :

`https://opdigitad.app.n8n.cloud/webhook/fellow`

La communication est chiffrée via HTTPS et authentifiée via le header `X-API-Key`.

Les données reçues par le webhook sont stockées dans la base **Supabase** privée de l'agence Digitad, accessible uniquement aux équipes ops et CN autorisées.

**Aucune donnée n'est partagée avec, vendue à, ou transmise à des tiers** en dehors de cet endpoint n8n privé.

## 4. Permissions Chrome

| Permission | Usage |
|---|---|
| `storage` | Mémoriser localement la clé API et les préférences utilisateur |
| `activeTab` | Lire la page Fellow active uniquement au moment du clic sur « Envoyer » |
| `clipboardRead` / `clipboardWrite` | Récupérer le transcript et l'AI Note via les boutons natifs « Copy » de Fellow |
| `host_permissions: fellow.app` | Injecter le bouton et lire le contenu des réunions |
| `host_permissions: n8n.cloud / n8n.io` | Envoyer les données au webhook configuré |

L'Extension n'active aucun script en dehors des pages `*.fellow.app`.

## 5. Droits de l'Utilisateur

L'Utilisateur peut à tout moment :
- Effacer ses données locales via l'interface de l'Extension
- Désinstaller l'Extension pour effacer tout stockage local
- Demander la suppression des données envoyées au webhook n8n en contactant l'équipe ops de Digitad

## 6. Cookies et tracking

L'Extension **n'utilise aucun cookie**, **aucun traqueur publicitaire**, **aucun service d'analytics** tiers.

## 7. Mineurs

L'Extension est un outil interne professionnel et n'est pas destinée aux mineurs de moins de 18 ans.

## 8. Modifications

Toute modification matérielle de cette politique sera signalée par mise à jour de la date en haut du document et communiquée aux Utilisateurs via le canal Slack interne.

## 9. Contact

Pour toute question relative à cette politique ou à vos données :

- **Email** : julia@digitad.ca
- **Code source** : https://github.com/Integral-Canada/brain-fellow (accès interne)

---

*Brain Fellow est une extension à usage interne distribuée en mode Unlisted sur le Chrome Web Store. Elle n'est pas disponible publiquement.*

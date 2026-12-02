# SecurLog

Application de main courante et de rondes pour la sécurité privée (PWA, Firebase).

- `index.html` : application complète (admin + agent)
- `sw.js`, `manifest.webmanifest`, `icon-*.png` : installation PWA et mode hors ligne
- `firestore.rules` : règles de sécurité à publier dans Firebase (Firestore › Règles)

## V20
Firebase Authentication, règles par rôle, export Word (admin), nouveau style téléphone / ordinateur. Lire `GUIDE-MISE-EN-PLACE.md` avant la mise en ligne.
Clés d'accès : déverrouillent l'écran sur l'appareil, en https.

## V16
Main courante refaite (filtres, historique, compléments, saisie admin, sans export CSV), plans de site en image ou PDF, carte stabilisée avec points des agents.

## V18
Demandes d'aide à la connexion (collection `helpRequests` : republier firestore.rules), heure de prise / fin de service, précision obligatoire pour la catégorie « Autre ».

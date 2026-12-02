# Mise en place de SecurLog V20

À faire **une seule fois**, par le propriétaire du projet Firebase `securlog-v2` (console.firebase.google.com). Prévoir un moment calme : la V19 ne fonctionnera plus dès la publication des nouvelles règles.

## Avant
1. Demandez à chaque agent d'ouvrir la V19 avec Internet et d'attendre « ✓ synchronisé ». Une saisie encore bloquée sur un téléphone serait refusée ensuite.
2. Firestore › Règles : copiez les règles actuelles dans un fichier, pour pouvoir revenir en arrière.
3. Firestore › Données › `users` : vérifiez qui a `role: "admin"`. La base étant ouverte jusqu'ici, n'importe qui a pu en ajouter. Corrigez si besoin.
4. Vérifiez qu'il n'existe **aucune** collection `accounts` ni `logins`, et aucun champ `authUid` dans `users`. S'il y en a, supprimez-les.

## Activer la connexion
5. Authentication › Commencer › Sign-in method › **Adresse e-mail/Mot de passe** : activer. Laissez « lien par e-mail » désactivé.
6. Authentication › Settings : laissez la création de compte par les utilisateurs autorisée (l'écran « Agents » en a besoin). Un compte créé ainsi par un inconnu n'a accès à rien. Vérifiez que la protection contre l'énumération des e-mails est active.
7. Authentication › Templates › Réinitialisation du mot de passe : langue **français**.

## Créer le premier administrateur
8. Authentication › Users › Ajouter un utilisateur : votre vraie adresse e-mail et un mot de passe long. Copiez l'**UID**.
9. Firestore › Données, créez :

| Document | Champs |
|---|---|
| `accounts/VOTRE_UID` | `login` (string) = `admin` |
| `logins/admin` | `email` (string) = votre e-mail en minuscules |
| `users/admin` (existe sans doute déjà : complétez-le) | `authUid` (string) = VOTRE_UID, `email` (string) = votre e-mail, `role` (string) = `admin`, `active` (boolean) = `true`, `name` (string) = votre nom |

10. Dans `users/admin`, supprimez les champs `salt`, `hash` et `passkeys` s'ils existent.

## Mettre en ligne
11. Firestore › Règles : collez `firestore.rules`, puis Publier. Faites l'étape 12 aussitôt.
12. Envoyez les fichiers de ce dossier sur votre hébergement, à la place de la V19.
13. Connectez-vous avec `admin` et votre nouveau mot de passe.
14. Écran **Agents** : vérifiez l'e-mail de chaque personne, puis « Activer la connexion ». Elle reçoit un e-mail pour choisir son mot de passe. L'historique est conservé.

## Vérifications avant de prévenir tout le monde
- [ ] Un agent ne voit que ses entrées, plus celles de ses sites s'il en a la permission.
- [ ] Un agent n'a pas d'écran Export.
- [ ] Un agent peut prendre son service, faire une ronde, scanner un QR et saisir une entrée, y compris hors ligne.
- [ ] Un compte désactivé est déconnecté.
- [ ] L'export Word s'ouvre, avec un agent puis avec tous.
- [ ] Firestore › Règles › simulateur : lecture de `users/admin` sans authentification = refusée.

## En cas de problème
Remettez la V19 et les anciennes règles copiées à l'étape 2. Attention : cela rouvre la base à tous et les comptes déjà activés n'ont plus d'ancien mot de passe. Solution provisoire uniquement.

## Limites connues
- Un identifiant exact permet de retrouver l'e-mail associé (nécessaire pour se connecter par identifiant). La liste n'est pas consultable. Pour l'éviter, laissez l'identifiant vide à la création : l'e-mail servira d'identifiant.
- L'e-mail d'un compte activé ne se change pas depuis le site.
- La clé d'accès déverrouille l'écran sur l'appareil ; elle ne remplace pas le mot de passe après une déconnexion.
- La position d'un agent n'est envoyée que si l'application est ouverte (limite des navigateurs).
- Sur iPhone et ordinateur, le lecteur QR de secours demande Internet à la première utilisation.
- Photos : 6 au maximum à la création d'une entrée, réduites avant l'envoi (la position GPS contenue dans la photo est retirée). Elles sont stockées dans Firestore et comptent dans son quota.
- Une ronde sans QR code ne prouve pas la présence sur place : l'agent valide d'un bouton.

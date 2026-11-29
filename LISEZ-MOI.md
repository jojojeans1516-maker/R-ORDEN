# RÉORDEN : de ce dossier au Play Store

Ce dossier est une application web installable (PWA). Le Play Store l'accepte
sous forme d'application Android « Trusted Web Activity » (TWA) qui affiche votre
site en plein écran. Je n'ai pas pu générer le fichier .aab moi-même
(pas d'accès réseau ni de clé de signature) : voici les étapes.

## 1. Héberger ce dossier en HTTPS, à la racine d'un domaine
Netlify, Cloudflare Pages, Firebase Hosting ou GitHub Pages (avec domaine perso).
Un sous-dossier ne convient pas : manifest.webmanifest, sw.js et
.well-known/assetlinks.json doivent être servis à la racine.
Vérifiez que https://VOTRE-DOMAINE/privacy.html s'ouvre (lien exigé par Google).
Remplacez [VOTRE E-MAIL DE CONTACT] dans privacy.html.

## 2. Générer l'application Android
Sur pwabuilder.com : entrez l'adresse de votre site, puis « Package for stores »
puis Android. Choisissez un identifiant de package définitif (ex. com.votrenom.reorden,
il ne pourra plus changer), laissez PWABuilder créer la clé de signature
et conservez le fichier de clé et ses mots de passe : sans eux, plus de mises à jour.
Vous obtenez un fichier .aab.

## 3. Compte et fiche Play Console
Créez un compte développeur Google Play (frais uniques, vérification d'identité).
Créez l'application, envoyez le .aab, puis remplissez :
- Fiche : nom RÉORDEN, description, captures d'écran du téléphone, icône 512 px (icons/icon-512.png),
  image de présentation 1024x500 à créer.
- Politique de confidentialité : https://VOTRE-DOMAINE/privacy.html
- Sécurité des données : aucune donnée collectée ni partagée (stockage local uniquement).
- Classification du contenu, public cible (adultes et grand public), application sans publicité.

## 4. Lier l'application au site (supprime la barre d'adresse)
Dans Play Console, Intégrité de l'application, Signature de l'application,
copiez l'empreinte SHA-256 du certificat. Collez-la, avec votre identifiant de package,
dans .well-known/assetlinks.json, puis redéployez le site.

## 5. Tests puis publication
Les comptes développeur personnels récents doivent en général faire un test fermé
avec un nombre minimal de testeurs pendant une durée minimale avant la production :
vérifiez les règles actuelles dans Play Console.

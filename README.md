# Calculateur caténaire

Fouille / blindage / LTV, console ou chaise (VZC 21417/o17535) et antibalançant (IGTE 21414/014257).
Application web installable (PWA), sans serveur : tout le calcul se fait dans `index.html`.

## Mise en ligne sur GitHub Pages
1. Créer un dépôt sur GitHub (ex. `calculateur-catenaire`).
2. Envoyer tous les fichiers de ce dossier à la racine du dépôt (bouton *Add file → Upload files*), y compris le dossier `icons`.
3. *Settings → Pages* : Source = *Deploy from a branch*, branche `main`, dossier `/ (root)`, puis *Save*.
4. Après 1 à 2 minutes, l'application est à : `https://<utilisateur>.github.io/<depot>/`.

## Installer sur Android (Chrome)
Ouvrir l'adresse, menu ⋮ → *Installer l'application* (ou *Ajouter à l'écran d'accueil*).
Après une première ouverture en ligne, elle fonctionne aussi hors ligne.

## Mettre à jour
Remplacer `index.html` dans le dépôt (*Add file → Upload files* ou modifier le fichier). Le service worker
prend d'abord la version en ligne, donc la mise à jour s'affiche au prochain chargement avec du réseau.
Si l'ancienne version reste affichée, changer `calc-catenaire-v1` en `-v2` dans `sw.js`.

## Confidentialité
Les tables (types de fouille, antibalançants, consoles) et les formules sont écrites dans `index.html`
et donc lisibles par toute personne ayant l'adresse. Un dépôt public rend aussi les fichiers publics.
Un dépôt privé avec Pages demande un abonnement GitHub payant. Pour protéger les données, il faut
faire les calculs côté serveur (Supabase).

## Contenu
- `index.html` : application complète
- `manifest.webmanifest`, `sw.js`, `icons/` : installation et mode hors ligne
- `.nojekyll` : empêche GitHub de retraiter les fichiers

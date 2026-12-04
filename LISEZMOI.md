# Carnet PDF : installation

Carnet PDF est une application web installable. Elle doit être mise en ligne une fois, à une adresse en https. Ensuite, chaque appareil l'installe avec sa propre icône, et elle fonctionne hors ligne. Les PDF et les notes restent dans la mémoire de chaque appareil : rien ne passe par un serveur.

## 1. Mettre l'application en ligne (une seule fois)

Le dossier contient seulement le code de l'application. Vos PDF et vos notes n'y sont jamais envoyés, ils restent sur vos appareils.

### Avec GitHub Pages (gratuit)

1. Sur github.com, créez un dépôt nommé `carnet-pdf`. Il doit être public pour que GitHub Pages soit gratuit.
2. Dans le dépôt, choisissez « Add file » puis « Upload files ». Déposez tout le contenu du dossier `carnet-pdf` (index.html, sw.js, manifest.webmanifest, et les dossiers icons et vendor), puis validez avec « Commit changes ».
3. Ouvrez Settings, puis Pages. Dans « Source », choisissez « Deploy from a branch », la branche `main` et le dossier `/ (root)`, puis Save.
4. Après une à deux minutes, l'adresse s'affiche, de la forme `https://VOTRE-COMPTE.github.io/carnet-pdf/`.

### Avec Netlify Drop

Ouvrez app.netlify.com/drop et glissez-y le dossier `carnet-pdf`. Créez un compte gratuit pour que le site reste en ligne.

## 2. Installer l'icône sur chaque appareil

Ouvrez l'adresse obtenue :

- iPhone et iPad, avec Safari : bouton Partager, puis « Sur l'écran d'accueil ».
- Android, avec Chrome : menu ⋮, puis « Installer l'application ». Le bouton « Installer » de l'application fait la même chose.
- Ordinateur, avec Chrome ou Edge : l'icône d'installation dans la barre d'adresse, ou le bouton « Installer » de l'application. Carnet PDF s'ouvre ensuite dans sa propre fenêtre.

Après le premier lancement, l'application s'ouvre même sans connexion.

## 3. Passer d'un appareil à l'autre

Chaque appareil garde ses propres PDF et notes. Pour les transférer, utilisez le bouton « Sauvegarde » :

1. Sur l'appareil de départ, choisissez « Exporter une sauvegarde ». Un fichier `carnet-pdf-sauvegarde-AAAA-MM-JJ.json` est créé.
2. Faites passer ce fichier sur l'autre appareil, par AirDrop, par mail, par une clé USB ou par un dossier cloud.
3. Sur l'autre appareil, choisissez « Importer une sauvegarde ». Les PDF manquants sont ajoutés, et chaque note garde sa version la plus récente.

Exportez une sauvegarde de temps en temps : si vous désinstallez l'application ou videz les données du navigateur, le contenu de l'appareil est effacé.

## 3 bis. Ouvrir un PDF directement dans Carnet PDF

- Android : dans Fichiers, Gmail, Drive ou le navigateur, touchez « Partager » sur un PDF, puis choisissez Carnet PDF. Le PDF s'ajoute à la bibliothèque et s'ouvre. S'il y est déjà, il est rouvert avec ses notes. Android ne permet pas à une application web de figurer dans « Ouvrir avec ».
- Ordinateur (Chrome ou Edge) : clic droit sur un PDF, « Ouvrir avec », puis Carnet PDF. Dans les réglages des applications par défaut de Windows ou de macOS, Carnet PDF peut devenir le lecteur de PDF par défaut.
- iPhone et iPad : cette intégration n'existe pas pour les applications web. Ouvrez le PDF depuis le bouton « Ouvrir » de l'application.

Après une mise à jour qui ajoute ces fonctions, Android peut mettre jusqu'à une journée à afficher Carnet PDF dans « Partager ». Pour aller plus vite : exportez une sauvegarde, désinstallez l'icône, réinstallez-la depuis le navigateur, puis importez la sauvegarde.

## 4. Mettre à jour l'application

Après avoir remplacé des fichiers en ligne, modifiez le numéro dans la ligne `const VERSION = ...` de `sw.js`, ainsi que le numéro affiché dans la fenêtre Sauvegarde de `index.html`. Les appareils prennent la nouvelle version au lancement suivant avec une connexion, et l'application se recharge seule une fois.

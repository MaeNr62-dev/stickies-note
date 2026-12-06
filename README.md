# 📌 Stickies Note

> Une application de pense-bêtes élégante, légère et multiplateforme (Windows & Android), inspirée des célèbres Stickies de Microsoft nommée Pense-bête.

> Cette appli n'est pas très gourmande, assure une synchronisation en temps réel via Supabase et reste compatible avec d'anciennes versions de Windows.

<div align="center">

[![Windows x64 Setup](https://img.shields.io/badge/Windows-v4.0.0%20(x64%20Setup)-blue?style=for-the-badge&logo=windows)](https://github.com/MaeNr62-dev/stickies-note/releases/latest/download/Stickies.Note.Setup.4.0.0.exe)
[![Windows Portable](https://img.shields.io/badge/Windows-Portable-orange?style=for-the-badge&logo=windows)](https://github.com/MaeNr62-dev/stickies-note/releases/latest/download/Stickies.Note.Portable.4.0.0.exe)
[![Android APK](https://img.shields.io/badge/Android-APK-green?style=for-the-badge&logo=android)](https://github.com/MaeNr62-dev/stickies-note/releases/latest/download/stickies-note-v4.0.0.apk)
[![Linktree](https://img.shields.io/badge/Linktree-Me%20suivre-purple?style=for-the-badge&logo=linktree)](https://linktr.ee/mae.nr62)

</div>

---

## ✨ Nouveautés & Fonctionnalités (v4.0.0)

- **Synchronisation Cloud en temps réel :** Vos notes se synchronisent instantanément entre votre PC Windows et votre appareil Android grâce à Supabase. Retrouvez vos modifications d'un appareil à l'autre sans effort.
- **Support multiplateforme complet :** Désormais disponible sous Windows (via Electron) et sur Android (via Capacitor) avec une interface adaptée à chaque usage.
- **Design minimaliste inspiré de macOS :** Coins arrondis, ombres douces et couleurs pastel personnalisables (jaune, vert, bleu, rose, violet, gris).
- **Persistance totale :** Vos notes, leurs positions à l'écran, leurs tailles et leurs couleurs sont sauvegardées automatiquement en temps réel (localement ou via le Cloud). Redémarrez votre PC ou votre téléphone, elles seront exactement là où vous les avez laissées.
- **Intégration Windows native :** 
  - Créez de nouveaux pense-bêtes en un clic droit directement sur le fond de votre bureau.
  - Gérez l'application et quittez-la proprement via la zone de notification (la petite flèche près de l'horloge).
- **Épinglage & Personnalisation :** Épinglez un pense-bête au premier plan pour qu'il reste toujours visible par-dessus vos fenêtres, verrouillez son contenu ou appliquez des polices personnalisées.

---

## 🚀 Guide d'installation et d'utilisation

### 1. Installation classique Windows (Installateur NSIS)
1. Téléchargez la version **Windows x64** (recommandée pour la plupart des PC récents) via le bouton ci-dessus.
2. Lancez l'exécutable d'installation (`Stickies.Note.Setup.4.0.0.exe`).
3. Suivez les étapes à l'écran. Un raccourci sera configuré et l'option de clic droit sur le bureau s'ajoutera automatiquement.
4. Connectez-vous à votre compte Cloud via l'icône de configuration pour synchroniser vos notes.

### 2. Mode Portable Windows (Sans installation)
Idéal pour transporter l'application sur une clé USB ou l'utiliser sans droits d'administrateur :
1. Téléchargez la version **Windows Portable**.
2. Placez le fichier `.exe` dans le dossier de votre choix sur votre ordinateur ou votre clé.
3. Lancez-le directement : les fichiers de configuration de vos notes se créeront automatiquement à côté de l'application.

### 3. Version Android (APK)
1. Téléchargez le fichier `.apk` Android depuis les liens de la version v4.0.0.
2. Installez l'application sur votre smartphone ou tablette Android.
3. Connectez-vous au même compte Cloud pour retrouver l'intégralité de vos pense-bêtes synchronisés.

---

## ⌨️ Astuces & Raccourcis

- **Créer une nouvelle note :** Cliquez sur le bouton `+` situé dans la barre de titre de n'importe quel pense-bête, ou faites un **clic droit sur le fond de votre bureau Windows** et sélectionnez *"Nouveau pense-bête"*.
- **Connexion Cloud :** Cliquez sur l'icône du nuage `☁️` dans la barre de titre pour lier votre application à votre compte et synchroniser vos données.
- **Épingler ou Verrouiller une note :** Utilisez les icônes dédiées de la barre de titre pour garder la note au premier plan (`📌`) ou empêcher l'édition de son contenu (`🔓`).
- **Changer la couleur :** Utilisez les pastilles de couleur pour basculer instantanément de ton.
- **Fermer / Quitter l'application :** Pour arrêter complètement l'application sous Windows, ouvrez la zone de notification (la petite flèche `^` près de l'horloge), faites un clic droit sur l'icône et choisissez **"Quitter Stickies Note"**.
- **Supprimer une note :** Cliquez sur la croix `✕`. Si la note est vide, elle se supprime instantanément ; une confirmation vous sera demandée si elle contient du texte.

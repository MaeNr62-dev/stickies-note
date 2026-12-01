# 📌 Stickies Note

> Une application de pense-bêtes de bureau élégante, légère et persistante pour Windows, inspirée des célèbres Stickies de microsoft nomée pense bête.

> Cette appli n'est pas très gourmand et aussi est compatibles avec d'anciennes versions de windows

<div align="center">

[![Télécharger x64](https://img.shields.io/badge/Télécharger-v1.1.0%20(x64)-blue?style=for-the-badge&logo=windows)](https://github.com/MaeNr62-dev/stickies-note/releases/latest/download/Stickies.Note.Setup.1.1.0.exe)
[![Télécharger x86 (Portable)](https://img.shields.io/badge/Télécharger-v1.1.0%20(x86%20/%20ia32)-orange?style=for-the-badge&logo=windows)](https://github.com/MaeNr62-dev/stickies-note/releases/latest/download/Stickies.Note.Portable.1.1.0.exe)
[![Linktree](https://img.shields.io/badge/Linktree-Me%20suivre-green?style=for-the-badge&logo=linktree)](https://linktr.ee/mae.nr62)

</div>

---

## ✨ Fonctionnalités

* **Design minimaliste inspiré de macOS :** Coins arrondis, ombres douces et couleurs pastel personnalisables (jaune, vert, bleu, rose, violet, gris).
* **Persistance totale :** Vos notes, leurs positions à l'écran, leurs tailles et leurs couleurs sont sauvegardées automatiquement en temps réel. Redémarrez votre PC, elles seront exactement là où vous les avez laissées.
* **Intégration Windows native :** 
  * Créez de nouveaux pense-bêtes en un clic droit directement sur le fond de votre bureau.
  * Gérez l'application et quittez-la proprement via la zone de notification (la petite flèche près de l'horloge).
* **Épinglage intelligent :** Épinglez un pense-bête au premier plan pour qu'il reste toujours visible par-dessus vos fenêtres.

---

## 🚀 Guide d'installation et d'utilisation

### 1. Installation classique (Installateur NSIS)
1. Téléchargez la version **x64** (recommandée pour la plupart des PC récents) via le bouton ci-dessus.
2. Lancez l'exécutable d'installation (`Stickies.Note.Setup.1.0.0.exe`).
3. Suivez les étapes à l'écran. Un raccourci sera configuré et l'option de clic droit sur le bureau s'ajoutera automatiquement.

### 2. Mode Portable (Sans installation)
Idéal pour transporter l'application sur une clé USB ou l'utiliser sans droits d'administrateur :
1. Téléchargez la version portable.
2. Placez le fichier `.exe` dans le dossier de votre choix sur votre ordinateur ou votre clé.
3. Lancez-le directement : les fichiers de configuration de vos notes se créeront automatiquement à côté de l'application.

---

## ⌨️ Astuces & Raccourcis

* **Créer une nouvelle note :** Cliquez sur le bouton `+` situé dans la barre de titre de n'importe quel pense-bête, ou faites un **clic droit sur le fond de votre bureau Windows** et sélectionnez *"Nouveau pense-bête"*.
* **Épingler une note :** Cliquez sur l'icône de la punaise `📌` dans la barre de titre pour l'empêcher de passer en arrière-plan.
* **Changer la couleur :** Utilisez les pastilles de couleur colorées au centre de la barre de titre pour basculer instantanément de ton.
* **Fermer / Quitter l'application :** Pour arrêter complètement l'application, ouvrez la zone de notification Windows (la petite flèche `^` près de l'horloge), faites un clic droit sur l'icône de l'application et choisissez **"Quitter Stickies Note"**.
* **Supprimer une note :** Cliquez sur la croix `✕`. Si la note est vide, elle se supprime instantanément ; une confirmation vous sera demandée si elle contient du texte.

---

## 🛠️ Pour les développeurs (Lancement en local)

Si vous souhaitez cloner le dépôt et lancer le projet en mode développement :

```bash
# Cloner le projet
git clone [https://github.com/MaeNr62-dev/stickies-note.git](https://github.com/MaeNr62-dev/stickies-note.git)

# Aller dans le dossier
cd mac-stickies-win

# Installer les dépendances
npm install

# Lancer l'application en mode dev
npm start

# Compiler l'exécutable pour Windows
npm run build

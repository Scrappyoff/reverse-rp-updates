# Reverse Roleplay — Launcher updates

🇫🇷 [Français](#-français) · 🇬🇧 [English](#-english)

---

## 🇫🇷 Français

Ce dépôt sert **uniquement à distribuer les mises à jour du launcher Reverse Roleplay**, le launcher de notre serveur roleplay privé pour GTA VI sur PC.

Il ne contient **pas** le code source du launcher, et ce n'est **pas** une page de téléchargement pour nouveaux joueurs.

### Comment ça marche

- Le launcher installé par le Setup officiel regarde ici, au démarrage et avant de jouer, s'il existe une version plus récente de lui-même.
- Chaque version est une release `launcher-vX.Y.Z` avec deux fichiers :
  - `ReverseRP-Launcher.exe` : le launcher ;
  - `ReverseRP-Launcher.exe.sig` : sa signature.
- Le launcher **refuse tout fichier qui n'est pas signé par la clé de l'administrateur du serveur**. Il vérifie aussi l'empreinte SHA-256 et ne revient jamais à une version plus ancienne.
- La mise à jour peut être coupée dans le launcher (**Paramètres › Launcher › Mises à jour automatiques**).

### Je veux jouer

Rejoins le Discord du serveur : le Setup y est donné aux membres. Le launcher seul, téléchargé ici, ne suffit pas pour se connecter au serveur.

### Un problème ?

Signale-le sur le Discord du serveur, avec le fichier `%LOCALAPPDATA%\ReverseRP\launcher.log`.

---

## 🇬🇧 English

This repository is **only used to deliver updates for the Reverse Roleplay launcher**, the launcher of our private roleplay server for GTA VI on PC.

It does **not** contain the launcher's source code, and it is **not** a download page for new players.

### How it works

- The launcher installed by the official Setup checks here, at startup and before playing, for a newer version of itself.
- Each version is a `launcher-vX.Y.Z` release with two files:
  - `ReverseRP-Launcher.exe`: the launcher;
  - `ReverseRP-Launcher.exe.sig`: its signature.
- The launcher **rejects any file that is not signed with the server administrator's key**. It also checks the SHA-256 hash and never goes back to an older version.
- Automatic updates can be turned off in the launcher (**Paramètres › Launcher › Mises à jour automatiques**).

### I want to play

Join the server's Discord: the Setup is shared with members there. The launcher downloaded on its own from here is not enough to connect to the server.

### Found a problem?

Report it on the server's Discord, with the file `%LOCALAPPDATA%\ReverseRP\launcher.log`.

<div align="center">

<img src="assets/jarvis-icon.png" width="96" alt="Logo Jarvis : un orbe cyan" />

# Jarvis

**Une fenetre, un bouton : tout l'environnement de dev Galakrond demarre.<br/>WSL, Docker, les services, les apps - Jarvis orchestre, vous regardez.**

[![Version](https://img.shields.io/github/v/release/Happykiller/jarvis-releases?label=version&color=45BCC2&style=flat-square)](../../releases/latest)
[![Telechargements](https://img.shields.io/github/downloads/Happykiller/jarvis-releases/total?label=t%C3%A9l%C3%A9chargements&color=45BCC2&style=flat-square)](../../releases)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20·%20x64-86A2D6?style=flat-square)
![WSL2](https://img.shields.io/badge/WSL2%20%2B%20Docker-requis-6FA98C?style=flat-square)

**[⬇ &nbsp;Telecharger la derniere version](../../releases/latest)**

</div>

## Pourquoi Jarvis

Demarrer Galakrond a la main, c'est une liste de corvees dans le bon ordre :
verifier que WSL et Docker repondent, faire un `git pull` sur huit depots, lancer
les conteneurs par vagues (infra, puis mail, puis l'API, puis les frontends), en
attendant que chacun soit vraiment pret - pas juste "le port ecoute". Puis ouvrir
VS Code, MongoDB Compass et Chrome sur les bonnes URLs.

Jarvis est une application **Windows native** ([Tauri](https://tauri.app),
backend Rust + interface React) qui vit dans la barre des taches et fait tout ca
depuis une seule fenetre :

| | |
|---|---|
| **Demarrage 1-clic** | toute la sequence de boot, dans l'ordre, avec les garde-fous de sante |
| **Dashboard live** | l'etat de chaque service en carte : en ligne / hors ligne, port, latence |
| **Orchestration visible** | un panneau de progression qui streame la sortie des commandes, ligne par ligne |

## Ce que Jarvis fait

- **Demarrage complet en un clic** - preflight WSL/Docker, `git pull --ff-only`
  parallele sur tous les depots, puis les phases Docker ordonnees (infrastructure,
  mail, api, frontends) avec attente de sante entre les phases. Un service non
  critique qui echoue n'abat pas le boot (demarrage degrade).
- **Un dashboard qui dit la verite** - chaque service est une carte : etat reel
  (sonde HTTP / conteneur / TCP), port, latence. Clic pour ouvrir son URL.
- **Redemarrage par service** - relancer un seul conteneur depuis sa carte, sans
  tout rebooter.
- **Lancement des apps compagnes** - VS Code (sur le dossier WSL distant), MongoDB
  Compass et Chrome (profil + onglets des services), une fois les services prets.
- **Barre des taches** - fermeture = reduction dans le tray, instance unique, et
  une bascule **"Lancer au demarrage"**.
- **Journaux integres** - chaque boot / redemarrage est enregistre et relisible
  depuis l'application (30 derniers, horodates).

## Installer

👉 **[Telecharger la derniere version](../../releases/latest)** - deux fichiers y
sont joints :

| Fichier | Pour qui |
|---|---|
| `Jarvis-<version>-x64-setup.exe` | **le plus simple** - double-clic, aucun droit d'administrateur, raccourci au menu Demarrer, desinstallation propre |
| `Jarvis-<version>-x64.msi` | pour les environnements qui imposent le format `.msi` |

**Windows affichera "Windows a protege votre ordinateur"** : le paquet n'est pas
signe - ce n'est pas une menace detectee, c'est l'absence de signature.

Plutot que de cliquer *Executer quand meme* sans rien verifier, deux gestes dans
PowerShell, une fois pour toutes : `Get-FileHash` pour comparer l'empreinte a
celle publiee dans la release, puis `Unblock-File` pour retirer le marquage
"telecharge depuis Internet". L'avertissement ne revient plus pour ce fichier. Les
commandes exactes et les empreintes de la version sont **en bas de la page de la
release**.

### Prerequis

Deux choses qu'aucun paquet ne peut embarquer :

- **WSL2**, avec la distribution `Debian`, **Docker** (backend WSL2) et le depot
  **Galakrond** a `/home/admin/galakrond` ;
- le **runtime WebView2** - deja present sur un Windows 11 a jour.

Pour les lanceurs : Windows Terminal, `code` sur le PATH, Google Chrome, MongoDB
Compass. Windows 10 (2004+) ou 11, 64 bits.

---

<div align="center">

<img src="assets/jarvis-icon.png" width="28" alt="" />

Ce depot ne contient que les binaires et leurs notes de version.<br/>
Les sources vivent dans **[Happykiller/jarvis](https://github.com/Happykiller/jarvis)**.

</div>

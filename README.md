<div align="center">

<img src="assets/jarvis-icon.png" width="96" alt="Logo de Jarvis : un orbe cyan" />

# Jarvis

**Une fenêtre, un bouton : tout l'environnement de dev Galakrond démarre.<br/>WSL, Docker, les services, les applications : Jarvis orchestre, vous regardez.**

[![Version](https://img.shields.io/github/v/release/Happykiller/jarvis-releases?label=version&color=45BCC2&style=flat-square)](../../releases/latest)
[![Téléchargements](https://img.shields.io/github/downloads/Happykiller/jarvis-releases/total?label=t%C3%A9l%C3%A9chargements&color=45BCC2&style=flat-square)](../../releases)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20·%20x64-86A2D6?style=flat-square)
![WSL2](https://img.shields.io/badge/WSL2%20%2B%20Docker-requis-6FA98C?style=flat-square)

**[⬇ &nbsp;Télécharger la dernière version](../../releases/latest)**

</div>

## Pourquoi Jarvis

Démarrer Galakrond à la main, c'est une liste de corvées à faire dans le bon ordre : vérifier que WSL et Docker répondent, mettre à jour huit dépôts, lancer les conteneurs par vagues en attendant que chacun soit vraiment prêt, puis ouvrir VS Code, MongoDB Compass et Chrome sur les bonnes adresses.

Jarvis est une application Windows native ([Tauri](https://tauri.app), Rust et React) qui vit dans la barre des tâches et fait tout cela depuis une seule fenêtre.

- **Démarrage complet en un clic** : WSL et Docker vérifiés, dépôts mis à jour en parallèle, conteneurs lancés dans l'ordre, chaque phase attendant que la précédente soit saine.
- **Un tableau de bord qui dit la vérité** : chaque service a sa carte, avec son état réel, son port et sa latence. Un clic ouvre son adresse.
- **Redémarrage à l'unité** : relancer un seul service depuis sa carte, sans tout reprendre.
- **Applications compagnes** : VS Code, MongoDB Compass et Chrome s'ouvrent une fois les services prêts.
- **Discret** : fermer la fenêtre la range près de l'horloge, et Jarvis peut se lancer avec Windows.
- **Journaux intégrés** : les 30 derniers démarrages se relisent depuis l'application.

Un service non critique qui échoue n'arrête pas le reste : le démarrage continue, en mode dégradé. Et la sortie des commandes défile en direct, ligne par ligne.

## Installer

👉 **[Télécharger la dernière version](../../releases/latest)**. Deux fichiers y sont joints :

| Fichier | Pour qui |
|---|---|
| `Jarvis-<version>-x64-setup.exe` | **le plus simple** : double-clic, aucun droit d'administrateur, raccourci au menu Démarrer, désinstallation propre |
| `Jarvis-<version>-x64.msi` | pour les environnements qui imposent le format `.msi` |

> ⚠️ **Windows affichera « Windows a protégé votre ordinateur »** : le paquet n'est pas signé. Ce n'est pas une menace détectée, c'est l'absence de signature.

Plutôt que de cliquer *Exécuter quand même* sans rien vérifier, deux gestes dans PowerShell, une fois pour toutes : `Get-FileHash` pour comparer l'empreinte à celle publiée dans la release, puis `Unblock-File` pour retirer le marquage « téléchargé depuis Internet ». L'avertissement ne revient plus pour ce fichier. Les commandes exactes et les empreintes sont **en bas de la page de la release**.

### Prérequis

Deux choses qu'aucun paquet ne peut embarquer :

- **WSL2**, avec la distribution `Debian`, **Docker** (moteur WSL2) et le dépôt **Galakrond** dans `/home/admin/galakrond` ;
- le **composant WebView2**, déjà présent sur un Windows 11 à jour.

Pour les lanceurs : Windows Terminal, `code` dans le PATH, Google Chrome et MongoDB Compass. Windows 10 (2004 ou plus récent) ou 11, 64 bits.

---

<div align="center">

<img src="assets/jarvis-icon.png" width="28" alt="" />

Ce dépôt ne contient que les binaires et leurs notes de version.<br/>
Les sources vivent dans **[Happykiller/jarvis](https://github.com/Happykiller/jarvis)**.

</div>

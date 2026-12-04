<p align="center">
  <img width="420" alt="KI-Tube" src="https://github.com/user-attachments/assets/b9296020-b293-4ffd-a040-0516c8821ca4" />
</p>

<h1 align="center">KI-Tube</h1>

<p align="center">
  Lecteur de musique Android moderne basé sur YouTube Music / OpenTune, personnalisé pour une expérience simple, rapide et en français.
</p>

<p align="center">
  <a href="https://github.com/KI-GEST/KI-TUBE/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/KI-GEST/KI-TUBE?display_name=tag&label=release"></a>
  <a href="https://github.com/KI-GEST/KI-TUBE/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/KI-GEST/KI-TUBE/total"></a>
  <a href="https://github.com/KI-GEST/KI-TUBE/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/license-GPL--3.0-blue"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white">
</p>

---

## Présentation

**KI-Tube** est un fork Android d’OpenTune orienté expérience utilisateur :
- interface en **français** par défaut,
- branding **KI-Tube**,
- mises à jour intégrées depuis GitHub,
- installation simple via APK.

Le projet est distribué en open source sous licence **GPL-3.0**.

## Fonctionnalités

- 🎵 Lecture de musique (YouTube Music)
- 🇫🇷 Interface en français par défaut
- 🔄 Mise à jour intégrée dans l’application
  - vérification à l’ouverture
  - bannière de mise à jour sur l’accueil
  - bouton manuel “Vérifier les mises à jour”
  - téléchargement en arrière-plan
  - installation automatique après téléchargement
- 🎧 Mini-lecteur amélioré (précédent / lecture-pause / suivant)
- 📱 Écran maintenu allumé pendant la lecture
- 🔍 Recherche avec historique et suggestions rapides
- 🚀 Premier lancement avec sélection d’artistes (Tunisie par défaut si pays non détecté)
- 🛠️ Page À propos / paramètres (version, licence, source, mise à jour)
- 🐞 Signalement de problème / crash via GitHub (rapport prérempli)
- 🔐 Politique de confidentialité publiée

## Téléchargement

Téléchargez la dernière version depuis :

- **Releases GitHub :** https://github.com/KI-GEST/KI-TUBE/releases/latest

Fichier recommandé :
- `KI-Tube-vX.Y.Z-universal.apk`

> Remarque : les versions `v1.3.5+` utilisent une clé de signature release dédiée. Si vous venez d’une ancienne version signée différemment, Android peut demander de désinstaller l’ancienne version avant d’installer la nouvelle.

## Installation

1. Télécharger l’APK depuis la page Releases.
2. Autoriser l’installation d’applications depuis la source (si demandé).
3. Installer l’APK.
4. Ouvrir KI-Tube.

## Mises à jour

KI-Tube vérifie les nouvelles versions publiées sur GitHub Releases :
- automatiquement à l’ouverture,
- ou manuellement depuis **Paramètres > Avancé > Vérifier les mises à jour**.

Lorsqu’une mise à jour est disponible, l’application propose le téléchargement puis lance l’installation.

## Confidentialité

Consultez la politique de confidentialité : [PRIVACY.md](./PRIVACY.md)

Résumé :
- pas de serveur de compte KI-Tube,
- données principalement stockées localement sur l’appareil,
- services tiers utilisés selon les fonctionnalités (YouTube/YouTube Music, GitHub, etc.).

## Build (développeurs)

Projet Android (Kotlin + Jetpack Compose).

```powershell
# Debug
.\tools\build.ps1 -Task :app:assembleDebug

# Release universal (depuis kitune/)
cd kitune
.\gradlew.bat :app:assembleRelease -PuniversalOnly=true
```

## Technologies

- Kotlin
- Jetpack Compose
- Android / Gradle
- YouTube Music / NewPipe Extractor (selon composants du projet)

## Licence

Ce projet est distribué sous licence **GNU GPL v3.0**.  
Voir [LICENSE](./LICENSE).

## Crédits

- Projet original / upstream : OpenTune
- Fork et personnalisation : **KI-GEST / KI-Tube**

## Support / Issues

- Issues : https://github.com/KI-GEST/KI-TUBE/issues
- Dépôt : https://github.com/KI-GEST/KI-TUBE

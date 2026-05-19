# securite-mobile-lab6x
> Réalisé par : **Yassir Kadouari**

## LAB 6 : Analyse statique d'un APK avec MobSF

> **Note :** Contrairement aux instructions initiales du TP, cette analyse a été réalisée sur ma machine locale sous **Fedora Linux**, en utilisant **Docker** pour faire tourner MobSF, sans avoir recours à la VM Mobexler.
### L'installation de l'APK via github   

<img width="1756" height="842" alt="image" src="https://via.placeholder.com/1756x842?text=Image+1" />  

## Étape 1: Créer le dossier de travail  

<img width="701" height="441" alt="image" src="step1_hash.png" />

## Étape 2: Créer le fichier de traçabilité  
  
<!-- (Pas d'image spécifique fournie pour cette étape) -->

## Étape 4: Calculer le hash SHA-256 de l'APK et voir la taille

- SHA-256 : 441eb7b10ba335ba4026f0ef3d63730a1706bd7fd6d2c63ba472b85bf499d77f

<img width="702" height="202" alt="image" src="step1_size.png" />

### Noter la version de MobSF  
- MobSF version v4.5.0

### L'heure de début d'analyse  
- 2026-05-19 18:19:54

## Lancement de MOBSF :
*(Sur Fedora via Docker)*

<img width="937" height="953" alt="image" src="https://via.placeholder.com/937x953?text=Login" />

## 📊 Analyse de l'APK

### ✅ APP SCORES
- **Security Score:** N/A/100
- **Trackers Detection:** 0 (bon !)

### ✅ FILE INFORMATION
- **File Name:** app-debug.apk
- **Size:** 0.05MB
- **Package Name:** com.example.alockwood.activitytransition
- **Main Activity:** com.example.alockwood.activitytransition.FirstActivity
- **Min SDK:** 21 | **Target SDK:** 21
- **Android Version:** 1.0 | **Version Code:** 1

### ✅ COMPOSANTS EXPOSÉS (CRITIQUE !)
Aucun composant dangereux n'est explicitement exporté dans cette application de démonstration très basique.

## 🔐 ANALYSE DES PERMISSIONS
L'application ne déclare **aucune** permission dans son manifeste. C'est une excellente pratique pour une application qui n'en a pas besoin.

## 🚨 ANALYSE DE SÉCURITÉ COMPLÈTE

### Vulnérabilités Critiques 🔴 HIGH
| # | Problème | Description |
|---|----------|-------------|
| 1 | **Vulnerable Android Version** | Target SDK 21 → Obsolète, manque des mécanismes modernes |

### Problèmes de Configuration 🟠 WARNING
| # | Problème | Détail |
|---|----------|--------|
| 2 | **Debug Enabled** | L'application est en mode debug (app-debug.apk) |

## 🔑 SECRETS HARDCODÉS
Aucun secret (AWS, API keys) détecté.

## 🌐 ANALYSE DES URLs TROUVÉES
Aucune URL suspecte n'a été détectée.

# TASK 7 - Corrélation OWASP MASVS   
- MSTG-PLATFORM-1: Cible d'API obsolète (21)

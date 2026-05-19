# Rapport d'Audit de Sécurité Mobile - Lab 6
> Réalisé par : **Yassir Kadouari**

## Introduction et Périmètre de l'Analyse
Ce rapport présente l'analyse statique détaillée d'une application Android (`app-debug.apk`). 
> **Note :** Contrairement aux instructions initiales du TP, cette analyse a été réalisée sur ma machine locale sous **Fedora Linux**, en utilisant **Docker** pour faire tourner MobSF, sans avoir recours à la VM Mobexler.

L'objectif principal de ce laboratoire est de se familiariser avec l'environnement d'analyse, d'évaluer les composants de l'application, de vérifier la gestion des permissions, ainsi que la configuration réseau et cryptographique, en s'appuyant sur les standards de l'industrie tels que l'OWASP MASVS.

---

## 1. Préparation de l'Environnement et Traçabilité

La première étape consistait à mettre en place un environnement de travail sécurisé et organisé pour garantir la traçabilité complète de l'analyse, une étape primordiale dans tout processus d'audit défensif.

- **Nom du fichier :** app-debug.apk
- **Taille du fichier :** 0.05MB (57263 octets)
- **Hash SHA-256 :** 441eb7b10ba335ba4026f0ef3d63730a1706bd7fd6d2c63ba472b85bf499d77f
- **Date de début de l'analyse :** 2026-05-19

**Preuves de traçabilité :**

<img src="step1_hash.png" width="700" alt="Hash de l'application" />
<img src="step1_size.png" width="700" alt="Taille de l'application" />

*(Capture de l'environnement alternatif)*
<img src="image_3.png" width="700" alt="Environnement" />

---

## 2. Déploiement et Configuration de MobSF

Le framework d'analyse de sécurité mobile (MobSF) a été déployé avec succès. Au lieu d'utiliser l'interface standard de Mobexler, le service a été instancié via Docker sur Fedora, assurant une isolation parfaite de l'environnement d'audit.

**Preuves d'interface et d'upload :**
<img src="image_4.png" width="700" alt="Capture MobSF" />
<img src="image_5.png" width="700" alt="Capture MobSF" />
<img src="image_6.png" width="700" alt="Capture MobSF" />

---

## 3. Analyse Statique et Résultats Globaux

L'application analysée (`com.example.alockwood.activitytransition`) s'est révélée être une application de démonstration basique, ce qui explique son architecture minimaliste.

### Informations Techniques de l'Application
- **Package Name:** com.example.alockwood.activitytransition
- **Main Activity:** com.example.alockwood.activitytransition.FirstActivity
- **Min SDK:** 21
- **Target SDK:** 21
- **Android Version:** 1.0 (Version Code: 1)

### Score de Sécurité Global
- **Security Score:** 50/100
- **Trackers Detection:** 0 (Aucun tracker publicitaire ou analytique tiers détecté)

**Aperçus supplémentaires :**
<img src="image_7.png" width="700" alt="Capture d'analyse" />
<img src="image_8.png" width="700" alt="Capture d'analyse" />
<img src="image_9.png" width="700" alt="Capture d'analyse" />

---

## 4. Analyse des Composants et des Permissions

Une analyse approfondie du manifeste Android a été conduite pour identifier d'éventuels risques de fuite de données ou d'abus de privilèges.

- **Permissions :** L'application ne déclare aucune permission dans son manifeste. C'est une excellente pratique de sécurité (principe du moindre privilège) justifiée par l'absence de fonctionnalités complexes requérant l'accès au matériel (caméra, stockage externe, etc.).
- **Composants Exportés :** Aucun composant (Activité, Service, Broadcast Receiver, Content Provider) n'est exporté de manière non sécurisée.

**Aperçus de la section composants :**
<img src="image_10.png" width="700" alt="Capture composants" />
<img src="image_11.png" width="700" alt="Capture permissions" />

---

## 5. Analyse de la Configuration Réseau et des Secrets

La configuration réseau et le code source décompilé ont été examinés pour détecter des clés hardcodées, des certificats mal configurés ou des endpoints non sécurisés.

- **Secrets Hardcodés :** L'analyse du code source n'a révélé aucune fuite d'informations sensibles (telles que des clés d'API, des mots de passe ou des identifiants de bases de données cloud).
- **Sécurité Réseau :** L'application ne définit aucune politique `networkSecurityConfig` spécifique, ce qui signifie qu'elle hérite de la configuration par défaut d'Android pour le SDK cible.
- **Endpoints :** Aucune URL HTTP ou HTTPS dangereuse ou pertinente n'a été détectée dans les ressources ou le code source.

**Preuves de l'analyse réseau/code :**
<img src="image_12.png" width="700" alt="Analyse réseau" />
<img src="image_13.png" width="700" alt="Analyse secrets" />

---

## 6. Vulnérabilités Identifiées et Corrélation OWASP MASVS

Bien que l'application soit sûre dans son code, quelques configurations liées à l'environnement de développement ont été repérées.

### Liste des Vulnérabilités

1. **Utilisation d'une version cible d'Android obsolète (Target SDK 21)**
   - **Niveau de risque :** Moyen
   - **Description :** L'API niveau 21 correspond à Android 5.0 (Lollipop). Cibler une ancienne version empêche l'application de bénéficier des protections système modernes offertes par les versions récentes d'Android.
   - **Corrélation MASVS :** MSTG-PLATFORM-1 (Assurance d'une plateforme sécurisée et à jour).
   - **Recommandation :** Mettre à jour `targetSdkVersion` vers la dernière version d'API disponible (API 34+).

2. **Mode Débogage Activé (android:debuggable="true")**
   - **Niveau de risque :** Élevé (Uniquement si déployé en production)
   - **Description :** Le flag de débogage est activé. Si cette version est publiée sur un store, elle pourrait être facilement attachée à un débogueur pour manipuler son exécution en temps réel.
   - **Corrélation MASVS :** MSTG-CODE-2 (L'application ne doit pas être en mode debug en production).
   - **Recommandation :** S'assurer que les builds de publication sont compilés avec `debuggable` défini sur false.

**Référence OWASP MASVS utilisée lors de l'audit :**
<img src="image_14.png" width="700" alt="MASVS Doc" />
<img src="image_15.png" width="700" alt="MASVS Doc 2" />

---

## Conclusion et Recommandations
L'application analysée démontre un très faible risque de compromission grâce à son approche minimaliste (aucune permission requise, aucun composant exposé, aucune communication réseau externe). Néanmoins, pour respecter pleinement les standards de sécurité en vue d'un déploiement professionnel, le développeur devra veiller à mettre à jour le SDK cible et à recompiler le projet en mode *Release* (sans flag de débogage) avant toute distribution.

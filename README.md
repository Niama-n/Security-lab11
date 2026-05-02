# Rapport de Lab 11 : Détection et Contournement de Root sur Android avec Frida

Ce document présente les travaux réalisés dans le cadre du Lab 11, portant sur l'analyse des mécanismes de détection de root dans les applications Android et leur neutralisation à l'aide de l'outil d'instrumentation dynamique **Frida**.

---

## 🎯 Objectifs du Lab

*   **Comprendre** les différentes techniques de détection du root (Java et Natif).
*   **Maîtriser** l'utilisation de Frida pour intercepter et modifier le comportement d'une application en temps réel (Hooking).
*   **Neutraliser** les sécurités anti-root et anti-debug sur une application cible.
*   **Diagnostiquer** les échecs et adapter les scripts de bypass.

> [!CAUTION]
> **Avertissement éthique :** Ces techniques ne doivent être utilisées que sur des applications et appareils pour lesquels vous détenez une autorisation explicite. Ce lab est strictement pédagogique.

---

## 🛠️ Préparation de l'Environnement

Avant de commencer, nous avons configuré l'environnement de test (émulateur ou appareil physique rooté).

### 1. Installation de Frida
Vérification des versions installées sur la machine hôte :
```powershell
frida --version
python -c "import frida; print(frida.__version__)"
adb devices
```

### 2. Démarrage du serveur Frida
Identification de l'architecture CPU et déploiement du `frida-server` :
```bash
adb shell getprop ro.product.cpu.abi
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
```

Vérification de la connectivité :
```bash
frida-ps -Uai
```

---

## 🔍 Analyse de l'Application Cible

L'application utilisée pour ce lab est **OWASP Uncrackable Level 1** (`owasp.mstg.uncrackable1`).

### Détection de Root dans le Code source
L'analyse statique (via JADX) révèle des contrôles stricts dès le lancement de l'application (`onCreate`) :

![Analyse statique - Détection de Root](./test/1.png)
*Figure 1 : Code source montrant les appels aux méthodes de détection de root.*

On observe que la classe `sg.vantagepoint.a.c` contient les méthodes `a()`, `b()` et `c()` responsables de vérifier la présence de fichiers suspects ou de tags de test.

---

## 🚀 Mise en œuvre du Bypass

### Étape 1 : Script de Hooking Java
Nous avons conçu un script `bypass_root.js` pour forcer ces méthodes à retourner `false` et bloquer l'arrêt de l'application via `System.exit()`.

![Script Frida - Bypass Root](./test/2.png)
*Figure 2 : Implémentation des hooks pour neutraliser les contrôles.*

### Étape 2 : Lancement et Injection
L'injection est réalisée dès le démarrage du processus pour devancer les vérifications :

```bash
frida -U -f owasp.mstg.uncrackable1 -l bypass_root.js --no-pause
```

![Console Frida - Succès du Bypass](./test/5.png)
*Figure 3 : Logs Frida confirmant l'installation du bypass et le forçage des retours à 'false'.*

---

## 💎 Extraction du Secret (Bonus)

Une fois la barrière du root franchie, l'objectif secondaire était de découvrir le secret caché de l'application. En analysant le code de vérification du secret, nous avons identifié une opération de déchiffrement AES.

![Code de déchiffrement AES](./test/3.png)
![Logique de vérification](./test/4.png)
*Figures 4 & 5 : Détails de la classe de chiffrement et de la méthode de vérification.*

Nous avons ajouté un hook sur la méthode de déchiffrement pour intercepter le secret en clair :

![Hooking du Secret](./test/6.png)
*Figure 6 : Interception du secret "I want to believe".*

### Validation finale
En saisissant le secret extrait dans l'application, nous obtenons le message de succès :

![Succès Uncrackable](./test/7.png)
*Figure 7 : Application déverrouillée avec succès.*

---

## 📝 Synthèse des techniques abordées

| Technique | Mécanisme | Solution Frida |
| :--- | :--- | :--- |
| **Java Check** | `File.exists()`, `Build.TAGS` | Hooking de `java.io.File` et `android.os.Build` |
| **Native Check** | `open()`, `access()` en C/C++ | Interceptor sur les fonctions de la `libc` |
| **Anti-Debug** | Scan des ports Frida (27042) | Hooking de `Socket.connect()` |
| **Anti-Frida** | Détection de l'agent en mémoire | Utilisation de serveurs renommés / modes furtifs |

---

## ✅ Livrables (Exercices pratiques)

1.  **Installation & Preuve :** Frida v16+ opérationnel sur PC et Android.
2.  **Visibilité :** `frida-ps -Uai` liste correctement les applications.
3.  **Bypass Java :** Démonstration réussie sur `Uncrackable1` avec logs consoles.
4.  **Bypass Natif (Trace) :** Utilisation de `frida-trace` pour identifier les appels système.

---
**Auteur :** Niama Naftaoui
**Date :** 02 Mai 2026
**Lab :** Sécurité Android - Lab 11

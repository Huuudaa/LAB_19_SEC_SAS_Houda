# LAB 19 : Snake - Résolution détaillée étape par étape (PwnSec CTF 2024 Mobile Hard)

## Objectif du challenge

L'application Android implémente plusieurs mécanismes de protection anti-reverse (détection de root, détection d'émulateur et détection de Frida via la librairie native). Elle lit un fichier YAML depuis le stockage externe et le parse en utilisant une version vulnérable de SnakeYAML (probablement la version 1.33, vulnérable à CVE-2022-1471).

L'objectif est d'exploiter cette vulnérabilité de désérialisation unsafe pour instancier une classe cachée nommée `BigBoss`. Cette classe charge une librairie native et, lorsqu'elle reçoit la bonne chaîne en paramètre, appelle une fonction JNI qui génère et affiche le flag dans les logs Android (logcat).

Contrairement à FireStorm, Frida ne peut pas être utilisé ici à cause des détections natives. La solution repose sur du patching statique de l'APK et une payload de désérialisation YAML.

**Niveau** : Hard
**Techniques principales** : Analyse statique approfondie (Jadx + apktool), patching Smali pour bypasser les anti-debug/anti-root, exploitation de désérialisation SnakeYAML (CVE-2022-1471), utilisation d'Intent via ADB, et récupération du flag via logcat.

---

## Étape 1 : Préparation de l'environnement

1. Téléchargez l'APK du challenge (`Snake.apk`).
2. Installez les outils nécessaires :
   - **Jadx-GUI** (pour l'analyse Java)
   - **apktool** (pour décompiler/recompiler en Smali)
   - **apksigner** ou **uber-apk-signer** (pour signer l'APK patché)
   - Un émulateur Android recommandé : API 28 ou inférieur (Android 9 ou moins) pour une meilleure compatibilité avec les protections du challenge.
3. Installez l'APK original pour tester les comportements :
   ```bash
   adb install snake.apk
   ```

*Note : L'application se ferme immédiatement si elle détecte un root, un émulateur ou Frida. C'est pourquoi un patching est obligatoire.*

## Étape 2 : Analyse statique approfondie avec Jadx

Ouvrez l'APK dans Jadx-GUI et explorez le code source décompilé.

<img width="1280" height="715" alt="image" src="https://github.com/user-attachments/assets/9f4ea450-633d-44cb-880f-7265b1ce332c" />

**Éléments clés à comprendre :**
- Package principal : `com.pwnsec.snake`
- Classe d'entrée : `MainActivity`

Dans `MainActivity`, recherchez la logique suivante (généralement dans `onCreate`) :
L'application vérifie la présence d'un extra Intent nommé `SNAKE` dont la valeur doit être exactement `BigBoss`.
Si cette condition est remplie, elle accède au stockage externe (`/sdcard/` ou `/storage/emulated/0/`), cherche un dossier nommé `Snake`, puis un fichier nommé `Skull_Face.yml`.
Le contenu du fichier YAML est lu et parsé avec SnakeYAML (classe `Yaml`).

**Classe importante : `BigBoss` (dans `com.pwnsec.snake.BigBoss`)**
Cette classe est la cible de l'exploitation :
- Elle charge une librairie native via `System.loadLibrary(...)`.
- Elle contient une méthode qui prend une chaîne en paramètre.
- Si la chaîne reçue est exactement `Snaaaaaaaaaaaaaake`, elle appelle une fonction native `stringFromJNI()` (ou équivalente).
- Cette fonction JNI génère dynamiquement le flag et l'affiche via `Log.d()` ou `Log.i()` dans les logs Android.

**Pourquoi cette conception ?**
Le développeur a caché la logique du flag dans une classe non utilisée normalement et protégée par des checks d'environnement. La vulnérabilité SnakeYAML permet de contourner cela en forçant l'instanciation de `BigBoss` avec le bon paramètre.

**Autres protections observées :**
- Détection de root (vérification de `Build.TAGS`, présence de fichiers comme `/system/app/Superuser.apk`, exécution de `su`, etc.).
- Détection d'émulateur (vérification de propriétés comme `ro.hardware`, `ro.product.model`, etc.).
- Détection de Frida (souvent dans la librairie native via des checks de processus ou de ports).

## Étape 3 : Patch Smali pour bypasser les détections (Root / Emulator / Frida)

Parce que les détections sont souvent implémentées en Java/Kotlin et compilées en Smali, on utilise apktool pour travailler au niveau bas niveau.

**Décompilation :**
```bash
apktool d snake.apk -o snake_smali
cd snake_smali/smali/com/pwnsec/snake/
```

**Comment patcher :**
Localisez les méthodes de détection (cherchez des strings comme "root", "su", "emulator", "frida", "test-keys", etc. dans Jadx d'abord pour trouver les classes concernées).
Dans le Smali, les checks retournent généralement true ou false. Pour bypasser, vous pouvez :
- Remplacer la condition (ex: `if-nez`) par un `goto` qui saute directement à la partie "safe".
- Forcer le retour de la fonction de détection à 0 (false) en modifiant la valeur de retour (`const/4 v0, 0x0` suivi de `return v0`).

**Recompilation et signature :**
```bash
apktool b snake_smali -o snake_patched.apk
apksigner sign --ks ton_keystore.jks snake_patched.apk
```

**Installation de la version patchée :**
```bash
adb install -r snake_patched.apk
```
*Conseil : Accordez la permission WRITE_EXTERNAL_STORAGE / READ_EXTERNAL_STORAGE si l'application la demande.*

## Étape 4 : Création du payload YAML (exploitation CVE-2022-1471)

Créez le dossier et le fichier sur le stockage externe de l'appareil :
```bash
adb shell mkdir -p /sdcard/Snake
```

Créez le fichier `Skull_Face.yml` sur votre machine avec le payload suivant :
```yaml
!!com.pwnsec.snake.BigBoss ["Snaaaaaaaaaaaaaake"]
```

**Explication du payload :**
- `!!com.pwnsec.snake.BigBoss` : C'est un global tag YAML qui demande à SnakeYAML d'instancier directement la classe Java `BigBoss` (comportement unsafe dans les versions < 2.0).
- `["Snaaaaaaaaaaaaaake"]` : Tableau contenant la chaîne exacte attendue par la méthode de `BigBoss`.

Transférez le fichier sur l'appareil :
```bash
adb push Skull_Face.yml /sdcard/Snake/Skull_Face.yml
```

## Étape 5 : Lancement de l'application avec l'Intent approprié

Démarrez `MainActivity` en passant l'extra Intent requis :
```bash
adb shell am start -n com.pwnsec.snake/.MainActivity -e SNAKE BigBoss
```

L'extra `-e SNAKE BigBoss` satisfait la condition dans `MainActivity`, ce qui déclenche alors la lecture du fichier `Skull_Face.yml`, son parsing avec SnakeYAML, l'instanciation de `BigBoss`, et finalement l'appel à la fonction native qui log le flag.

## Étape 6 : Récupération du flag via logcat

Le flag n'est pas affiché à l'écran, mais imprimé dans les logs système :
```bash
# Filtre spécifique
adb logcat | grep -i "PWNSEC"

# Ou plus large pour voir tous les logs de l'application
adb logcat | grep -i "snake"
```
<img width="1280" height="204" alt="image" src="https://github.com/user-attachments/assets/4e2b5648-d996-4a92-9f40-bf228aad43e6" />


### Flag attendu
```text
PWNSEC{W3'r3_N0t_T00l5_0f_The_g0v3rnm3n7_0R_4ny0n3_3ls3}
```

---

## Remarques supplémentaires et conseils avancés

- La difficulté principale réside dans le contournement des protections anti-root/anti-frida et dans la compréhension du flux : Intent -> lecture fichier -> désérialisation SnakeYAML -> exécution native.
- Si le patching Smali est trop complexe, cherchez d'abord toutes les occurrences de `Build.TAGS`, `su`, `frida` ou `isEmulator` dans Jadx pour localiser rapidement les méthodes à modifier.
- La fonction native génère le flag dynamiquement (probablement avec des opérations sur des strings ou une seed), c'est pourquoi il n'apparaît pas en clair dans l'APK.
- Testez sur un émulateur propre (sans root) après patching pour éviter des détections résiduelles.

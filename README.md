# Rapport d'analyse statique - Pizza recipes 

## Informations générales
- **Date d'analyse :** 26 avril 2026, 20:18 
- **Analyste :** Ali
- **APK analysé :** `pizza.apk`  (SHA-256 : `7def8c514f65bcb1d92403945d498618e0567dbd51b40796da4acf0f1aeb7cd6`) 
- **Version :** 1.0 
- **Outils utilisés :** MobSF v4.5.0 

## Résumé exécutif
L'application présente un niveau de risque **CRITICAL RISK**  avec un score de sécurité de **27/100**. Elle a reçu la note globale **F**. L'analyse statique a identifié plusieurs vulnérabilités majeures, notamment une signature via certificat de débogage et l'activation du mode `debuggable`, rendant l'application impropre à une distribution publique.

## Vulnérabilités critiques

1. **Application signée avec un certificat de débogage**
   - **Sévérité :** Élevée (High) 
   - **Catégorie MASVS :** MSTG-CODE-1
   - **Description :** L'application est signée avec un certificat de débogage, ce qui ne doit jamais être le cas pour une version de production.
   - **Preuve :** `CN=Android Debug, O=Android, C=US`.
   - **Impact :** Risque de sécurité lié à l'utilisation de clés non sécurisées et identifiables.
   - **Remédiation :** Utiliser un certificat de production privé pour signer l'APK.

2. **Algorithme de hachage vulnérable (SHA1)**
   - **Sévérité :** Élevée (High) 
   - **Catégorie MASVS :** MSTG-CRYPTO-1
   - **Description :** L'application est signée avec l'algorithme SHA1, connu pour ses faiblesses face aux collisions.
   - **Preuve :** `Hash Algorithm: sha1`.
   - **Impact :** Intégrité de la signature potentiellement compromise par des attaques de collision.
   - **Remédiation :** Passer à un algorithme de hachage plus robuste comme SHA-256.

3. **Support de versions Android obsolètes (minSdk=17)**
   - **Sévérité :** Élevée (High) 
   - **Catégorie MASVS :** MSTG-PLATFORM-1
   - **Description :** L'application peut être installée sur des versions Android 4.2-4.2.2 non patchées.
   - **Preuve :** `minSdk=17`.
   - **Impact :** Exposition à de multiples vulnérabilités système non corrigées sur les anciens appareils.
   - **Remédiation :** Revoir le `minSdkVersion` vers l'API 29 (Android 10) pour garantir des mises à jour de sécurité raisonnables.

4. **Mode débogage activé**
   - **Sévérité :** Élevée (High) 
   - **Catégorie MASVS :** MSTG-RESILIENCE-2
   - **Description :** L'attribut `android:debuggable=true` est activé, facilitant l'accès aux classes d'aide au débogage et aux traces de pile.
   - **Preuve :** Présent dans le manifeste et `BuildConfig.java`.
   - **Impact :** Facilite grandement l'ingénierie inverse et l'analyse dynamique par un attaquant.
   - **Remédiation :** Désactiver le mode débogage pour les builds de production.

## Autres observations
- **Janus Vulnerability :** L'application est vulnérable car elle utilise uniquement les schémas de signature v1/v2 sur d'anciennes versions d'Android.
- **AllowBackup :** Le flag `android:allowBackup` est à `true`, permettant la copie des données via ADB.

## Recommandations prioritaires
1. **Re-signer l'application** avec un certificat de production sécurisé et désactiver le mode debug.
2. **Mettre à jour le SDK minimal** vers l'API 29.
3. **Désactiver la sauvegarde automatique** des données dans le manifeste si elles sont sensibles.

## Annexes
- **Permissions dangereuses :** 0/25 permissions typiques des malwares détectées.
- **Composants :** 3 Activités détectées. 0 composant exporté.
- **Endpoints :** Analyse de comportement complétée.

### Images
Téléchargement des différentes couches de l'image Docker officielle de MobSF via la commande docker pull.

![Image 1](img/1.png)

Lancement et initialisation du conteneur MobSF v4.5.0 sur le port 8000 avec génération d'une clé API REST

![Image 2](img/2.png)

Tableau de bord des résultats pour pizza.apk affichant un score de sécurité critique de 27/100 et les détails du package.
![MobSF Result](img/mobsf-result.png)

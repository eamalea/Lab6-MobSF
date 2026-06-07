# Lab 6 : Analyse Statique d'Applications Android (APK) avec MobSF

Ce dépôt contient la documentation et les templates nécessaires pour réaliser le **Lab 6 - Analyse Statique d'Applications Android (APK)** à l'aide du framework de sécurité **MobSF (Mobile Security Framework)**.

> [!IMPORTANT]
> **Cadre Légal & Déontologique**
> Ce lab s'inscrit dans un cadre strictement pédagogique et défensif. Vous devez analyser uniquement l'APK pédagogique fourni ou vos propres versions debug. Ne jamais cibler d'applications du Play Store ou tierces sans autorisation explicite.

---

## 🎯 Objectifs Pédagogiques

* **Comprendre** le processus d'analyse statique d'un fichier APK.
* **Identifier** les composants et permissions sensibles d'une application Android.
* **Interpréter** un rapport d'analyse de sécurité mobile automatique.
* **Associer** les vulnérabilités aux standards de l'industrie (**OWASP MASVS / MASTG**).
* **Rédiger** un rapport d'audit de sécurité professionnel et formuler des remédiations actionnables.

---

## 📂 Structure du Projet

Ce dépôt est organisé de manière à structurer vos livrables intermédiaires et votre rapport d'audit final :

* [`.gitignore`](./.gitignore) : Fichiers exclus du suivi de version Git.
* [`templates/analyse_info.txt`](./templates/analyse_info.txt) : Informations de traçabilité de l'analyse.
* [`templates/permissions.txt`](./templates/permissions.txt) : Liste des permissions dangereuses identifiées.
* [`templates/composants_exportes.txt`](./templates/composants_exportes.txt) : Inventaire des composants exposés.
* [`templates/config_reseau.txt`](./templates/config_reseau.txt) : Analyse de la configuration de sécurité réseau.
* [`templates/endpoints.txt`](./templates/endpoints.txt) : Liste des URLs et endpoints détectés.
* [`templates/vulnerabilites.txt`](./templates/vulnerabilites.txt) : Secrets hardcodés et failles critiques.
* [`templates/correlation_masvs.txt`](./templates/correlation_masvs.txt) : Mappage OWASP MASVS et tests additionnels MASTG.
* [`templates/rapport_final.md`](./templates/rapport_final.md) : Modèle du rapport d'audit final.

---

## 🚀 Guide Étape par Étape

### Étape 1 : Préparation de l'environnement (VM Mobexler)
1. Démarrez la VM **Mobexler** et connectez-vous.
2. Créez un dossier de travail daté dans le terminal :
   ```bash
   mkdir -p ~/apk_analysis/$(date +%Y-%m-%d)
   cd ~/apk_analysis/$(date +%Y-%m-%d)
   ```
3. Placez l'APK à analyser dans ce dossier.
4. Calculez l'empreinte SHA-256 pour garantir l'intégrité du fichier :
   ```bash
   sha256sum app-debug.apk > apk_hash.txt
   cat apk_hash.txt
   ```
5. Renseignez les informations de base dans votre fichier de traçabilité en vous basant sur le modèle [`templates/analyse_info.txt`](./templates/analyse_info.txt).

### Étape 2 : Lancement de MobSF
1. Ouvrez un terminal dans la VM et démarrez MobSF :
   ```bash
   cd ~/tools/Mobile-Security-Framework-MobSF
   ./run.sh 127.0.0.1:8000
   ```
2. Ouvrez le navigateur Firefox et accédez à [http://127.0.0.1:8000](http://127.0.0.1:8000).

### Étape 3 : Importation et Analyse
1. Glissez-déposez le fichier APK ou cliquez sur **Upload & Analyze** dans l'interface de MobSF.
2. Attendez la fin de l'analyse statique (2 à 10 minutes).
3. Notez le **Security Score** global et l'heure de fin dans vos métadonnées de traçabilité.

### Étape 4 : Analyse du Manifeste et des Permissions
1. Consultez la section **App Information** (nom de package, SDK minimum/cible, debuggable, allowBackup).
2. Examinez la liste des permissions et complétez [`templates/permissions.txt`](./templates/permissions.txt) avec les permissions jugées dangereuses.
3. Repérez les composants (Activities, Services, Receivers, Providers) ayant l'attribut `android:exported="true"` ou un `intent-filter` et remplissez [`templates/composants_exportes.txt`](./templates/composants_exportes.txt).

### Étape 5 : Analyse Réseau
1. Recherchez le fichier `network_security_config.xml`.
2. Inspectez la présence de `android:usesCleartextTraffic="true"` (permettant le HTTP en clair).
3. Notez la configuration dans [`templates/config_reseau.txt`](./templates/config_reseau.txt) et listez les endpoints trouvés dans [`templates/endpoints.txt`](./templates/endpoints.txt).

### Étape 6 : Audit du Code et des Secrets
1. Explorez la section **Code Analysis** et vérifiez la pertinence des alertes (en éliminant les faux positifs).
2. Vérifiez la section **Hardcoded Secrets** (clés d'API, tokens, credentials en clair).
3. Remplissez [`templates/vulnerabilites.txt`](./templates/vulnerabilites.txt) avec vos observations confirmées.

### Étape 7 : Corrélation OWASP MASVS
1. Associez chaque vulnérabilité majeure identifiée à une règle du standard **OWASP MASVS** (ex: `MSTG-STORAGE-14` pour une clé d'API hardcodée).
2. Identifiez au moins 2 tests complémentaires du guide **OWASP MASTG** pour approfondir l'analyse (ex: injection de code dynamique ou interception réseau).
3. Renseignez ces éléments dans [`templates/correlation_masvs.txt`](./templates/correlation_masvs.txt).

---

## 📝 Rapport d'Audit de Sécurité

Le livrable final attendu est un mini-rapport synthétique. Utilisez le modèle pré-structuré fourni dans :
👉 **[`templates/rapport_final.md`](./templates/rapport_final.md)**

### Conseils pour un bon rapport :
* **Priorisation** : Mettez en avant les vulnérabilités les plus critiques.
* **Preuves** : Mentionnez systématiquement les fichiers, classes ou lignes de code concernés.
* **Actionnabilité** : Proposez des remédiations claires et applicables directement par les développeurs.
* **Concision** : Le corps du rapport doit faire 1 à 2 pages maximum (détails en annexes).

---

## 🛠️ Dépannage (Troubleshooting)

### MobSF ne démarre pas
* Vérifiez qu'aucun autre service n'écoute sur le port `8000` (`netstat -tuln` ou `ss -tuln`).
* Vérifiez les dépendances Python ou relancez : `./run.sh 127.0.0.1:8000`.

### Erreur lors de l'upload de l'APK
* Vérifiez que le fichier APK n'est pas corrompu.
* Rafraîchissez la page MobSF ou vérifiez les logs d'erreurs dans le terminal MobSF.

### Présence de Faux Positifs
* L'analyse statique automatisée produit souvent des faux positifs. Validez manuellement chaque alerte en inspectant le code décompilé ou les fichiers de ressources avant de l'ajouter au rapport critique.

---

## 📚 Ressources Officielles

* 🐙 [MobSF GitHub Repository](https://github.com/MobSF/Mobile-Security-Framework-MobSF)
* 📖 [Android Security Documentation](https://source.android.com/docs/security)
* 🌐 [Network Security Configuration](https://developer.android.com/privacy-and-security/security-config)
* 🛡️ [Android Developer Security Best Practices](https://developer.android.com/privacy-and-security/security-best-practices)
* 🎯 [OWASP Mobile Application Security (MAS)](https://mas.owasp.org/)
* 📚 [OWASP MASVS (Standard)](https://mas.owasp.org/MASVS/)
* 🧪 [OWASP MASTG (Testing Guide)](https://mas.owasp.org/MASTG/)

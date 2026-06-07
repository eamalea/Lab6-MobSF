# Rapport d'analyse statique - [Nom de l'application]

## Informations générales
- **Date d'analyse :** [date]
- **Analyste :** [nom]
- **APK analysé :** [nom_fichier.apk] (SHA-256: [hash])
- **Version :** [version]
- **Outils utilisés :** MobSF v[version] dans VM Mobexler v[version]

---

## Résumé exécutif
*Fournissez ici un résumé de 3 à 5 lignes des principales découvertes et une évaluation du niveau de risque global (Faible / Moyen / Élevé / Critique).*

---

## Vulnérabilités critiques / majeures (Top 3-5)

### 1. [Titre vulnérabilité 1]
- **Sévérité :** [Critique / Élevée / Moyenne / Faible]
- **Catégorie MASVS :** [ex: MSTG-STORAGE-1]
- **Description :** [Description factuelle du problème identifié]
- **Preuve :** [Localisation précise du fichier, de la classe ou de la configuration]
- **Impact :** [Conséquences possibles de l'exploitation de cette vulnérabilité]
- **Remédiation :** [Solution technique ou organisationnelle proposée]

### 2. [Titre vulnérabilité 2]
- **Sévérité :** [Critique / Élevée / Moyenne / Faible]
- **Catégorie MASVS :** [ex: MSTG-CRYPTO-4]
- **Description :** [Description factuelle]
- **Preuve :** [Localisation précise]
- **Impact :** [Conséquences possibles]
- **Remédiation :** [Solution proposée]

### 3. [Titre vulnérabilité 3]
- **Sévérité :** [Critique / Élevée / Moyenne / Faible]
- **Catégorie MASVS :** [ex: MSTG-NETWORK-1]
- **Description :** [Description factuelle]
- **Preuve :** [Localisation précise]
- **Impact :** [Conséquences possibles]
- **Remédiation :** [Solution proposée]

---

## Autres observations & Avertissements
- *[Avertissement 1]*
- *[Avertissement 2]*

---

## Recommandations prioritaires
1. **[Priorité 1]** : [Action concrète à mener]
2. **[Priorité 2]** : [Action concrète à mener]
3. **[Priorité 3]** : [Action concrète à mener]

---

## Annexes techniques

### A. Liste des permissions dangereuses
| Permission | Description | Justification / Risque |
| :--- | :--- | :--- |
| `android.permission.ACCESS_FINE_LOCATION` | Accès à la position précise | [Exemple de risque] |

### B. Composants exportés
- *[Composant 1]* (ex: Activity `com.example.app.MainActivity` - android:exported="true")

### C. Endpoints & Domaines identifiés
- `http://api.exemple.com/v1` (Trafic non chiffré)
- `https://prod.exemple.com/v1`

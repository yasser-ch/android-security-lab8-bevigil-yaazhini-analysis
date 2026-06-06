# 📊 Lab 8 : Analyse de Posture et Exposition d'Applications Mobiles avec BeVigil et Yaazhini

## Repo Name : `android-security-lab8-bevigil-yaazhini-analysis`

---

## Objectif

Réaliser un **audit défensif** d'application mobile en utilisant **BeVigil** (analyse externe/OSINT) et **Yaazhini** (analyse statique interne) pour cartographier la surface d'attaque, identifier les expositions potentielles, trier les résultats et produire un rapport d'analyse exploitable.

---

## Objectifs Pédagogiques

- Organiser un audit défensif d'application mobile
- Collecter des signaux d'exposition avec BeVigil et Yaazhini
- Trier les résultats et identifier les faux positifs
- Corréler les constats avec les standards OWASP MASVS
- Produire un rapport d'analyse exploitable

---

## ⚠️ Règles & Périmètre (Obligatoires)

**Travailler UNIQUEMENT sur :**
- APK pédagogique fourni par l'enseignant
- Application interne autorisée
- Domaine/cible explicitement autorisé(e)

**Interdictions formelles :**
- Exploiter les vulnérabilités découvertes
- Effectuer des tests intrusifs
- Contourner des mécanismes de sécurité
- Cibler des applications non autorisées

---

## Glossaire

| Terme | Définition |
|-------|-----------|
| BeVigil | Plateforme d'analyse de sécurité mobile (CloudSEK) |
| Yaazhini | Outil d'analyse statique pour applications mobiles |
| OSINT | Open Source Intelligence — collecte d'infos publiques |
| Hardcoding | Intégration directe de données dans le code source |
| Faux positif | Alerte incorrecte ne désignant pas une vraie vulnérabilité |
| Triage | Classification et priorisation des problèmes identifiés |
| Posture de sécurité | État global de la sécurité d'un système |

---

## Workflow

```
Préparation & Périmètre
        │
        ▼
Analyse avec BeVigil (externe/OSINT)
        │
        ▼
Analyse avec Yaazhini (interne/statique)
        │
        ▼
Triage & Normalisation
        │
        ▼
Corrélation OWASP
        │
        ▼
Rédaction Rapport
        │
        ▼
Nettoyage & Clôture
```

---

## Structure des Dossiers

```
lab-mobile-security/
├── 00-scope/
│   ├── scope.md
│   └── application_pedagogique.apk (ou targets.txt)
├── 01-bevigil/
│   ├── bevigil_export.json
│   └── bevigil_notes.md
├── 02-yaazhini/
│   ├── [rapport yaazhini]
│   └── yaazhini_notes.md
├── 03-triage/
│   ├── triage.csv
│   └── owasp_mapping.md
├── 04-report/
│   └── rapport_final.md
├── analyse_info.txt
├── commands.log
└── checklist_fin.md
```

---

## Tâche 0 — Règles, Périmètre et Éthique

```powershell
mkdir 00-scope

@"
# Périmètre d'analyse
Cible : [Nom de l'application ou du domaine]
Propriétaire : [Propriétaire]
Autorisation : [Référence au cours]
Type : APK pédagogique fourni par l'enseignant
Limites : Pas d'exploitation, pas de tests intrusifs
Date de début : $(Get-Date -Format "yyyy-MM-dd")
Durée prévue : 2 heures
"@ | Out-File -FilePath "00-scope\scope.md" -Encoding utf8
```

---

## Tâche 1 — Préparation du Workspace et Traçabilité

```powershell
mkdir 01-bevigil, 02-yaazhini, 03-triage, 04-report

@"
Date: $(Get-Date -Format "yyyy-MM-dd")
Analyste: [Prénom Nom]
Cible: [Nom de l'application]
Artefact: [Nom du fichier APK]
Provenance: [Enseignant / Projet de cours]
Hash: [À remplir]
Versions outils:
  - BeVigil: [version]
  - Yaazhini: [version]
"@ | Out-File -FilePath "analyse_info.txt" -Encoding utf8

"# Log des commandes - $(Get-Date -Format "yyyy-MM-dd HH:mm:ss")" | Out-File -FilePath "commands.log" -Encoding utf8
```

---

## Tâche 2 — Préparer l'Artefact

### Option A — APK pédagogique
```powershell
Copy-Item -Path "[chemin]\application_pedagogique.apk" -Destination "00-scope\"
$hash = Get-FileHash -Path "00-scope\application_pedagogique.apk" -Algorithm SHA256
$hash.Hash  # noter ce hash dans analyse_info.txt
```

### Option B — Domaine autorisé
```powershell
@"
example.com
api.example.com
"@ | Out-File -FilePath "00-scope\targets.txt" -Encoding utf8
```

---

## Tâche 3 — Analyse BeVigil

**Via interface web :**
1. Accéder à BeVigil (URL fournie par l'enseignant)
2. Créer un projet : `LAB-BEGINNER-YYYYMMDD`
3. Importer la cible autorisée
4. Explorer les sections : Assets, Endpoints, URLs, Technologies
5. Exporter les résultats (format JSON recommandé)
6. Sauvegarder dans `01-bevigil/bevigil_export.json`

```powershell
Move-Item -Path "[téléchargements]\[fichier].json" -Destination "01-bevigil\bevigil_export.json"
```

---

## Tâche 4 — Collecte BeVigil : Notes d'Analyse

```powershell
@"
# Notes d'analyse BeVigil

## Ce qui est certain
- [Éléments avec preuves directes]

## Ce qui est hypothèse
- [Éléments supposés avec justification]

## Domaines et sous-domaines
-

## Endpoints et APIs
-

## URLs HTTP/HTTPS
-

## Emails et identifiants
-

## Technologies détectées
-
"@ | Out-File -FilePath "01-bevigil\bevigil_notes.md" -Encoding utf8
```

**Éléments à documenter (minimum 5) :**

| Catégorie | Ce qu'on cherche |
|-----------|-----------------|
| Domaines | Sous-domaines associés à l'app |
| Endpoints | URLs d'API (`/api/v1/`, `/rest/`) |
| URLs HTTP | Communications non chiffrées |
| Emails | Adresses dans le code/métadonnées |
| Technologies | Frameworks, bibliothèques, versions |

---

## Tâche 5 — Analyse Yaazhini

```powershell
# Exécutable Windows
& "[chemin_yaazhini]\yaazhini.exe" -apk "00-scope\application_pedagogique.apk" -output "02-yaazhini"

# Script Python
python "[chemin_yaazhini]\yaazhini.py" --apk "00-scope\application_pedagogique.apk" --output "02-yaazhini"
```

---

## Tâche 6 — Collecte Yaazhini : Indices d'Exposition

```powershell
@"
# Notes d'analyse Yaazhini

### Élément 1: [Nom/Type]
- Localisation: [Chemin dans le rapport]
- Description: [Description]
- Impact potentiel: [Hypothèse]
- Remédiation: [Suggestion]

### Élément 2: [...]
"@ | Out-File -FilePath "02-yaazhini\yaazhini_notes.md" -Encoding utf8
```

**Éléments à rechercher :**

| Catégorie | Indicateurs |
|-----------|------------|
| Secrets | `api_key`, `password`, `token`, `secret` |
| Endpoints hardcodés | URLs complètes dans le code |
| Config sensibles | `debuggable=true`, `allowBackup=true`, `cleartextTraffic=true` |
| Permissions excessives | CAMERA, LOCATION, CONTACTS sans justification |
| Composants exposés | `exported=true` sans protection |

> ⚠️ Ne jamais copier la valeur réelle d'un secret — écrire `[MASQUÉ]`

---

## Tâche 7 — Normalisation et Dédoublonnage

```powershell
"ID,Source,Élément,Preuve,Confiance,Sévérité,Impact,Recommandation,Référence OWASP,Statut" | Out-File -FilePath "03-triage\triage.csv" -Encoding utf8
```

**Format des entrées :**
```
FIND-001,BeVigil,API Key exposée,bevigil_export.json:assets,Forte,High,Accès non autorisé,Utiliser stockage sécurisé,MASVS-STORAGE-1,Confirmé
FIND-002,Yaazhini,Communication en clair,yaazhini_report:network,Moyenne,Medium,Interception possible,Implémenter TLS,MASVS-NETWORK-1,À confirmer
FIND-003,BeVigil+Yaazhini,Backup activé,Manifest + BeVigil,Forte,Medium,Extraction de données,Désactiver allowBackup,MASVS-STORAGE-4,Confirmé
```

**Règles de dédoublonnage :**
- Source unique → `BeVigil` ou `Yaazhini`
- Corroboré par les deux → `BeVigil+Yaazhini` (confiance augmentée)
- Minimum 10 lignes (ajouter des entrées "RAS" si nécessaire)

---

## Tâche 8 — Corrélation OWASP

**Références :**
- MASVS : https://mas.owasp.org/MASVS/
- MASTG : https://mas.owasp.org/MASTG/

### Tableau de Correspondance

| Vulnérabilité | Catégorie MASVS | Référence |
|--------------|----------------|-----------|
| Secret hardcodé | MASVS-STORAGE | V2.1 |
| Communication HTTP | MASVS-NETWORK | V5.1 |
| Backup activé | MASVS-STORAGE | V2.8 |
| Mode debug en prod | MASVS-RESILIENCE | V8.3 |
| Composant exporté | MASVS-PLATFORM | V6.1 |

```powershell
@"
# Mapping OWASP

## FIND-001: API Key exposée
- Catégorie OWASP: MASVS-STORAGE
- Référence: V2.1
- Justification: Les clés API sont des données sensibles à stocker de manière sécurisée

## FIND-002: Communication en clair
- Catégorie OWASP: MASVS-NETWORK
- Référence: V5.1
- Justification: Les données en transit doivent être protégées par TLS
"@ | Out-File -FilePath "03-triage\owasp_mapping.md" -Encoding utf8
```

---

## Tâche 9 — Mini-Rapport d'Audit

```markdown
# Rapport d'Analyse de Sécurité Mobile

## A. Informations Générales
- Date : [date]
- Analyste : [nom]
- Cible : [app/domaine]
- Hash APK : [SHA-256]
- Outils : BeVigil vX.Y, Yaazhini vX.Y

## B. Résumé Exécutif
[5 lignes max : constats principaux + niveau de risque global]

## C. Top 5 Constats

### 1. [Titre — ID]
- Sévérité : [High/Medium/Low/Info]
- Preuve : [localisation]
- Impact : [conséquences]
- Remédiation : [action corrective]
- OWASP : [MASVS-XXX]

## D. Faux Positifs Notables
[Liste avec justification]

## E. Recommandations Prioritaires
1. [Action prioritaire 1]
2. [Action prioritaire 2]
3. [Action prioritaire 3]

## F. Annexes
- exports BeVigil → 01-bevigil/
- rapport Yaazhini → 02-yaazhini/
- triage.csv → 03-triage/
```

---

## Tâche 10 — Nettoyage et Clôture

```powershell
@"
# Checklist de fin d'analyse

## Périmètre et traçabilité
- [ ] Scope clairement défini et respecté
- [ ] Hash de l'APK documenté
- [ ] commands.log complet

## Collecte et analyse
- [ ] Exports BeVigil sauvegardés
- [ ] Rapport Yaazhini sauvegardé
- [ ] Notes d'analyse complètes (5+ éléments chacune)

## Triage et reporting
- [ ] triage.csv rempli (10+ lignes)
- [ ] Mapping OWASP pour 5+ constats
- [ ] Rapport final complet

## Sécurité
- [ ] Aucun secret exposé (remplacé par [MASQUÉ])
- [ ] Aucune donnée personnelle exposée

Signé : [Prénom Nom] — $(Get-Date -Format "yyyy-MM-dd")
"@ | Out-File -FilePath "checklist_fin.md" -Encoding utf8
```

---

## Grille de Sévérité

| Niveau | Critère | Exemple |
|--------|---------|---------|
| 🔴 High | Impact direct sur confidentialité/intégrité | Clé API exposée |
| 🟡 Medium | Impact indirect ou limité | Backup activé |
| 🟢 Low | Conditions spécifiques requises | URL HTTP en dev |
| ℹ️ Info | Observation sans impact direct | Version framework |

---

## Troubleshooting

| Problème | Solution |
|---------|---------|
| BeVigil ne retourne rien | Vérifier le nom exact, documenter l'absence de résultats |
| Erreur parsing Yaazhini | Vérifier l'intégrité de l'APK (`Test-Path`, `Get-Acl`) |
| Trop de faux positifs | Appliquer "preuve + impact + reproductibilité" |
| Export impossible | Capturer des screenshots, documenter manuellement |
| Sévérité difficile | Classer "Medium" par défaut avec justification |

---

## Référence du Lab

- **Numéro du lab :** 8 (Sécurité Android)
- **Titre :** Analyse de Posture et Exposition d'Applications Mobiles
- **Outils :** BeVigil, Yaazhini
- **Standards :** OWASP MASVS, OWASP MASTG
- **Concepts clés :** OSINT mobile, analyse statique, triage, rapport d'audit, corrélation OWASP

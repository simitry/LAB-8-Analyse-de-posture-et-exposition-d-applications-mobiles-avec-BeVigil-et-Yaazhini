# Rapport d'analyse de sécurité mobile

## A. Informations générales
- **Date**: 2026-05-06
- **Analyste**: Mohamed DOUASSI
- **Cible**: Diva / Damn Insecure and Vulnerable App
- **Package**: `jakhar.aseem.diva`
- **Version/Hash**: SHA-256 `5cefc51fce9bd760b92ab2340477f4dda84b4ae0c5d04a8c9493e4fe34fab7c5`
- **Outils utilisés**: BeVigil export public, analyse statique de type Yaazhini. Yaazhini n'a pas été exécuté car l'exécutable local était non signé.

## B. Résumé exécutif
L'analyse de l'application Diva a permis de consolider **12 constats** : 2 High, 5 Medium, 3 Low et 2 Info.
Les risques les plus importants concernent les secrets/données sensibles hardcodés, la construction de requêtes SQL et l'exposition potentielle de composants Android.
Les résultats BeVigil et l'analyse interne se recoupent notamment sur la SQL Injection, les chaînes sensibles et les URLs.
Le niveau de risque global est évalué à **Medium à High** dans un contexte pédagogique, car l'application est volontairement vulnérable.
Aucun secret réel n'est exposé dans ce rapport : les valeurs sensibles sont masquées avec `[MASQUÉ]`.

## C. Top 5 constats

### 1. API Key hardcodée — FIND-002
- **Sévérité**: High
- **Preuve**: `classes.dex` / indices liés à `APICredsActivity.java`, valeur masquée `[MASQUÉ]`.
- **Impact**: Une clé API stockée dans l'APK peut être extraite par analyse statique et réutilisée hors de l'application.
- **Remédiation**: Supprimer les clés du client mobile, passer par un backend et utiliser des jetons courts avec contrôle côté serveur.
- **Référence OWASP**: MASVS-STORAGE-1

### 2. Credentials/données sensibles hardcodés — FIND-003
- **Sévérité**: High
- **Preuve**: `SQLInjectionActivity.java` / insertions SQLite, valeurs masquées `[MASQUÉ]`.
- **Impact**: Des données sensibles ou de démonstration peuvent être extraites directement depuis l'APK.
- **Remédiation**: Retirer les données sensibles du code, utiliser des jeux de test non sensibles et nettoyer les ressources avant publication.
- **Référence OWASP**: MASVS-STORAGE-1

### 3. Requêtes SQL non paramétrées — FIND-001
- **Sévérité**: Medium
- **Preuve**: BeVigil `Non-parameterized SQL Query` + analyse de `SQLInjectionActivity.java`.
- **Impact**: Une entrée utilisateur non filtrée peut permettre d'accéder à des enregistrements non prévus dans la base locale.
- **Remédiation**: Utiliser des requêtes paramétrées, `selectionArgs` et une validation stricte des entrées.
- **Référence OWASP**: MASVS-CODE-4

### 4. Content Provider de notes potentiellement exposable — FIND-006
- **Sévérité**: Medium
- **Preuve**: `NotesProvider` / URI `content://jakhar.aseem.diva.provider.notesprovider/notes`.
- **Impact**: Si le provider est exporté sans permission, une autre application pourrait accéder à des notes ou données internes.
- **Remédiation**: Définir `android:exported="false"` si l'accès externe n'est pas nécessaire, ou utiliser une permission `signature`.
- **Référence OWASP**: MASVS-PLATFORM-1

### 5. URL HTTP hardcodée — FIND-005
- **Sévérité**: Medium
- **Preuve**: BeVigil `assets/URL` + analyse interne : `http://payatu.com`.
- **Impact**: Si cette URL est utilisée pour des communications applicatives, les données peuvent être interceptées ou modifiées.
- **Remédiation**: Utiliser HTTPS et une configuration réseau stricte qui interdit le trafic clair.
- **Référence OWASP**: MASVS-NETWORK-1

## D. Faux positifs notables
- **Aucun malware détecté — FIND-011** : observation informative BeVigil, ne prouve pas l'absence totale de risque.
- **Aucun tracker détecté — FIND-012** : observation informative BeVigil, à confirmer par analyse dynamique si nécessaire.
- **Bibliothèque native JNI — FIND-008** : la présence d'une librairie native n'est pas une vulnérabilité seule ; elle mérite seulement une analyse complémentaire.

## E. Recommandations prioritaires
1. **Supprimer tous les secrets et données sensibles du client mobile**, puis déplacer les accès sensibles côté serveur avec jetons temporaires.
2. **Corriger les accès aux données locales**, notamment en remplaçant les requêtes SQL concaténées par des requêtes paramétrées.
3. **Durcir la configuration Android**, en protégeant les composants exportés et en imposant HTTPS pour les communications réseau.

## F. Annexes
- Export BeVigil : `01-bevigil/bevigil_export.json`
- Notes BeVigil : `01-bevigil/bevigil_notes.md`
- Rapport Yaazhini/statique : `02-yaazhini/yaazhini_report.json`
- Notes Yaazhini/statique : `02-yaazhini/yaazhini_notes.md`
- Triage : `03-triage/triage.csv`
- Mapping OWASP : `03-triage/owasp_mapping.md`
- Checklist finale : `checklist_fin.md`

# Mapping OWASP

> Références utilisées : OWASP MASVS v2.x / MASTG. Les mappings ci-dessous sont faits selon la nature de chaque constat et restent à valider dans un audit complet.

## FIND-001: Requêtes SQL non paramétrées
- **Catégorie OWASP**: MASVS-CODE
- **Référence spécifique**: MASVS-CODE-4
- **Justification**: Le constat concerne l’absence de validation/sanitation d’entrées non fiables pouvant mener à une injection SQL.

## FIND-002: API Key hardcodée
- **Catégorie OWASP**: MASVS-STORAGE
- **Référence spécifique**: MASVS-STORAGE-1
- **Justification**: Une clé API est une donnée sensible et ne doit pas être stockée de manière extractible dans le client mobile.

## FIND-003: Credentials/données sensibles hardcodés
- **Catégorie OWASP**: MASVS-STORAGE
- **Référence spécifique**: MASVS-STORAGE-1
- **Justification**: Les identifiants, mots de passe ou données assimilées doivent être stockés de façon sécurisée ou retirés du client.

## FIND-004: Possible secret dans strings.xml
- **Catégorie OWASP**: MASVS-STORAGE
- **Référence spécifique**: MASVS-STORAGE-2
- **Justification**: Les ressources APK peuvent provoquer une fuite involontaire de données sensibles si des secrets y sont inclus.

## FIND-005: URL HTTP hardcodée
- **Catégorie OWASP**: MASVS-NETWORK
- **Référence spécifique**: MASVS-NETWORK-1
- **Justification**: Le trafic réseau doit être protégé selon les bonnes pratiques actuelles, notamment avec TLS/HTTPS.

## FIND-006: Content Provider de notes potentiellement exposable
- **Catégorie OWASP**: MASVS-PLATFORM
- **Référence spécifique**: MASVS-PLATFORM-1
- **Justification**: Les mécanismes IPC Android, dont les Content Providers, doivent être utilisés de manière sécurisée.

## FIND-007: Activités sensibles déclenchables par intent
- **Catégorie OWASP**: MASVS-PLATFORM
- **Référence spécifique**: MASVS-PLATFORM-1
- **Justification**: Les intents et composants exportés sont des mécanismes IPC et doivent être protégés contre les appels non autorisés.

## FIND-008: Bibliothèque native JNI présente
- **Catégorie OWASP**: MASVS-RESILIENCE
- **Référence spécifique**: MASVS-RESILIENCE-2
- **Justification**: La logique native peut être modifiée ou analysée ; la résilience couvre les mesures anti-altération et protection du code.

## FIND-009: APK signé avec certificat Debug
- **Catégorie OWASP**: MASVS-RESILIENCE
- **Référence spécifique**: MASVS-RESILIENCE-2
- **Justification**: Un build de production doit préserver l’intégrité de l’application et être signé avec une clé release protégée.

## FIND-010: Bibliothèques Android Support anciennes
- **Catégorie OWASP**: MASVS-CODE
- **Référence spécifique**: MASVS-CODE-1
- **Justification**: Les dépendances et plateformes obsolètes augmentent l’exposition aux failles connues et aux correctifs manquants.

## FIND-011: Aucun malware détecté
- **Catégorie OWASP**: N/A
- **Référence spécifique**: N/A
- **Justification**: Observation informative, pas un constat de faiblesse MASVS.

## FIND-012: Aucun tracker détecté
- **Catégorie OWASP**: N/A
- **Référence spécifique**: N/A
- **Justification**: Observation informative, pas un constat de faiblesse MASVS.

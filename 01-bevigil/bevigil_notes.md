# Notes d'analyse BeVigil

## Ce qui est certain
- L’application analysée est **Diva** avec le package **jakhar.aseem.diva**.
- Le rapport BeVigil affiche un score global de sécurité de **8.2 / 10**, classé **GOOD**.
- BeVigil a détecté **2 vulnérabilités de sévérité Medium**.
- La vulnérabilité principale détectée est liée à des **requêtes SQL non paramétrées**.
- Le fichier concerné est : `sources/jakhar/aseem/diva/SQLInjectionActivity.java`.
- BeVigil a détecté **6 chaînes sensibles potentielles** dans `resources/res/values/strings.xml`.
- BeVigil a détecté **4 assets de faible sévérité**, dont des URLs et un chemin de fichier.
- BeVigil indique **0 malware détecté**.
- BeVigil indique **0 tracker détecté**.
- BeVigil détecte **3 bibliothèques tierces** : Android Support Library, Android Support v4 et Android Support v7.

## Ce qui est hypothèse
- Les requêtes SQL non paramétrées peuvent indiquer une vulnérabilité de type **SQL Injection**, mais cela doit être confirmé par des tests dynamiques.
- Les chaînes sensibles détectées peuvent contenir des secrets, identifiants ou valeurs importantes, mais leur criticité dépend du contenu exact.
- Les URLs détectées peuvent correspondre à des endpoints utilisés par l’application, mais elles doivent être vérifiées manuellement.
- Le chemin de fichier détecté peut donner des informations sur la structure interne de l’application, mais il ne représente pas forcément une vulnérabilité exploitable.

## Points d'intérêt
- Vérifier le fichier `SQLInjectionActivity.java` pour comprendre comment les requêtes SQL sont construites.
- Tester les champs de saisie liés à la base de données afin de confirmer ou non une injection SQL.
- Examiner `strings.xml` pour identifier les chaînes sensibles ou secrets potentiels.
- Vérifier les URLs détectées pour savoir si elles sont encore actives.
- Contrôler les permissions de l’application, notamment les permissions classées comme risquées.
- Analyser les bibliothèques tierces pour vérifier si elles sont anciennes ou vulnérables.

## Domaines et sous-domaines
- Aucun domaine ou sous-domaine confirmé dans les données exportées.
- À vérifier manuellement à partir des URLs détectées dans BeVigil.

## Endpoints et APIs
- Aucun endpoint API confirmé directement dans l’export.
- Les URLs détectées peuvent potentiellement correspondre à des endpoints, mais elles nécessitent une vérification manuelle.

## URLs HTTP/HTTPS
- BeVigil a détecté **3 URLs** dans `resources/res/values/strings.xml`.
- Les URLs exactes doivent être consultées dans le rapport BeVigil ou dans le fichier `strings.xml`.

## Emails et identifiants
- Aucun email confirmé.
- Le champ contact indique : **NA**.
- BeVigil signale toutefois **6 possibles secrets** dans `resources/res/values/strings.xml`, à analyser manuellement.

## Technologies détectées
- Android
- Android Support Library
- Android Support v4
- Android Support v7
- APKID détecté : 1 élément
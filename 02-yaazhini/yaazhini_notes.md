# Notes d'analyse Yaazhini

> Remarque : Yaazhini n'a pas été exécuté directement, car l'exécutable téléchargé était non signé. Ce livrable reproduit une analyse statique de type Yaazhini à partir de l'APK fourni, sans exécuter l'outil non vérifié.

## Éléments identifiés

### Élément 1: Secret / API Key hardcodée
- **Localisation**: `classes.dex` / indices liés à `APICredsActivity.java`
- **Description**: Des chaînes liées à des identifiants API sont présentes dans l'application. La valeur exacte de la clé est masquée : `API Key: [MASQUÉ]`.
- **Impact potentiel**: Une clé API stockée dans l'APK peut être extraite par analyse statique et réutilisée hors de l'application.
- **Remédiation suggérée**: Ne pas stocker de clés API sensibles dans le client mobile. Utiliser un serveur backend, des jetons temporaires et des contrôles côté serveur.

### Élément 2: Données sensibles hardcodées dans SQLite
- **Localisation**: `classes.dex` / indices liés à `SQLInjectionActivity.java`
- **Description**: Des instructions SQL d'insertion contiennent des utilisateurs, mots de passe et numéros de carte de crédit de démonstration. Les valeurs sensibles sont masquées : `[MASQUÉ]`.
- **Impact potentiel**: Toute personne pouvant extraire l'APK peut retrouver les données codées en dur et comprendre la structure de la base locale.
- **Remédiation suggérée**: Supprimer les données sensibles du code source et utiliser uniquement des données factices non sensibles pour les tests.

### Élément 3: Injection SQL potentielle
- **Localisation**: `classes.dex` / `SQLInjectionActivity.java`
- **Description**: Le module `Diva-sqli` et la table `sqliuser(user, password, credit_card)` indiquent un scénario d'injection SQL pédagogique.
- **Impact potentiel**: Une requête construite avec une entrée utilisateur non filtrée pourrait permettre de lire plusieurs enregistrements, y compris des données sensibles.
- **Remédiation suggérée**: Utiliser des requêtes paramétrées, `selectionArgs`, et valider les entrées utilisateur.

### Élément 4: Content Provider de notes exposable
- **Localisation**: `classes.dex` / `NotesProvider` / URI `content://jakhar.aseem.diva.provider.notesprovider/notes`
- **Description**: Un Content Provider nommé `NotesProvider` est présent. Il peut être accessible depuis l'extérieur si sa configuration Manifest l'autorise.
- **Impact potentiel**: Risque d'accès non autorisé aux notes si le provider est exporté sans protection.
- **Remédiation suggérée**: Mettre `android:exported="false"` lorsque l'accès externe n'est pas nécessaire, ou ajouter une permission de niveau signature.

### Élément 5: Activités sensibles accessibles via intents
- **Localisation**: `classes.dex` / `APICredsActivity`, `APICreds2Activity`
- **Description**: Des actions d'intent ont été détectées : `jakhar.aseem.diva.action.VIEW_CREDS` et `jakhar.aseem.diva.action.VIEW_CREDS2`.
- **Impact potentiel**: Si ces activités sont exportées ou mal protégées, une autre application pourrait tenter d'afficher des credentials.
- **Remédiation suggérée**: Vérifier l'appelant, limiter l'export des activités et ne jamais exposer de secrets via l'interface client.

### Élément 6: Bibliothèque native JNI
- **Localisation**: `lib/*/libdivajni.so`
- **Description**: L'APK contient une bibliothèque native `libdivajni.so` pour plusieurs architectures.
- **Impact potentiel**: Le code natif peut contenir de la logique sensible ou des chaînes cachées nécessitant une analyse séparée.
- **Remédiation suggérée**: Analyser les bibliothèques natives avec un outil adapté et éviter d'y stocker des secrets.

### Élément 7: APK signé avec un certificat Debug
- **Localisation**: `META-INF/CERT.RSA`
- **Description**: Le certificat détecté est `CN=Android Debug, O=Android, C=US`.
- **Impact potentiel**: Pour un lab pédagogique c'est acceptable, mais une application de production ne doit pas être signée avec une clé debug.
- **Remédiation suggérée**: Utiliser une clé release protégée pour les builds de production.

### Élément 8: URL HTTP hardcodée
- **Localisation**: `classes.dex` / ressources compilées
- **Description**: Une URL HTTP a été détectée : `http://payatu.com`.
- **Impact potentiel**: Si l'URL est utilisée pour des communications applicatives, le trafic pourrait être intercepté.
- **Remédiation suggérée**: Utiliser HTTPS et une configuration réseau stricte.

## Résumé
- Nombre d'éléments documentés : 8
- Secrets réels exposés dans ce document : non, valeurs sensibles masquées
- Type d'analyse : statique, sans exécution de l'APK ni de Yaazhini

# Vérifications de cette adaptation

Vérifications exécutées le 6 décembre 2026 avec Java 21. Commande Maven : `mvnw.cmd -B -ntp test` dans chaque module (le wrapper fourni par un autre projet est utilisé pour le POM racine sans wrapper de ecom-ms-app).

## Résultats Maven

### inventory-service

- Résultat : succès.
- Tests run: 1, Failures: 0, Errors: 0, Skipped: 0

### order-service

- Résultat : échec / vérification bloquée.
- Cause identifiée : Le démarrage du test appelle le service inventaire sur localhost:8087/api/products ; connexion refusée.
- Tests run: 1, Failures: 0, Errors: 1, Skipped: 0

```text
[ERROR] Tests run: 1, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 20.35 s <<< FAILURE! -- in io.github.abdoheddaya.orderservice.OrderServiceApplicationTests
[ERROR] io.github.abdoheddaya.orderservice.OrderServiceApplicationTests.contextLoads -- Time elapsed: 0.025 s <<< ERROR!
[ERROR] Errors:
[ERROR]   OrderServiceApplicationTests.contextLoads ╗ IllegalState Failed to load ApplicationContext for [WebMergedContextConfiguration@702f99a5 testClass = io.github.abdoheddaya.orderservice.OrderServiceApplicationTests, locations = [], classes = [io.github.abdoheddaya.orderservice.OrderServiceApplication], contextInitializerClasses = [], activeProfiles = [], propertySourceDescriptors = [], propertySourceProperties = ["org.springframework.boot.test.context.SpringBootTestContextBootstrapper=true"], contextCustomizers = [org.springframework.boot.test.context.PropertyMappingContextCustomizer@0, org.springframework.boot.test.context.filter.ExcludeFilterContextCustomizer@5c48c0c0, org.springframework.boot.test.json.DuplicateJsonObjectContextCustomizerFactory$DuplicateJsonObjectContextCustomizer@64bc21ac, org.springframework.boot.test.autoconfigure.OnFailureConditionReportContextCustomizerFactory$OnFailureConditionReportContextCustomizer@ce5a68e, org.springframework.test.context.support.DynamicPropertiesContextCustomizer@0, org.springframework.boot.webmvc.test.autoconfigure.WebDriverContextCustomizer@4f8969b0, org.springframework.boot.web.server.context.SpringBootTestRandomPortContextCustomizer@8a589a2, org.springframework.boot.test.context.SpringBootTestAnnotation@94147f51], resourceBasePath = "src/main/webapp", contextLoader = org.springframework.boot.test.context.SpringBootContextLoader, parent = null]
```

### root

- Résultat : succès.
- Tests run: 1, Failures: 0, Errors: 0, Skipped: 0

## Frontend Angular

- `npm ci --ignore-scripts --no-audit --no-fund` : succès.
- `npm run build` : succès, avertissement de budget initial (627,76 kB pour un seuil de 500 kB).
- `npm test -- --watch=false` : échec TypeScript TS2724 : le test existant importe `authGuard`, mais le fichier exporte `AuthGuard`. Aucun fichier Angular de code ou de test n’a été modifié par cette adaptation.

## Contrôles statiques et limites

- Cohérence des chemins et des espaces de noms Java, XML des POM, liens locaux Markdown et `git diff --check` : succès.
- Maven Wrapper et ses avis de tiers : inchangés.
- Historique d’origine conservé ; seules les modifications de cette adaptation sont attribuées au responsable du dépôt.
- Les dépendances externes, les versions de frameworks et la logique métier n’ont pas été mises à niveau dans le cadre de cette adaptation.
- Le moteur Docker local est arrêté : aucun scénario fonctionnel complet avec conteneurs n’a été validé.
- Les captures historiques sont retirées de la version courante pour éviter la republication de données personnelles et de secrets de démonstration. Elles restent dans l’historique conservé ; révoquer tout identifiant réel qui y aurait figuré.
- Aucune licence de projet trouvée ni licence ajoutée : publication sur la base de l’autorisation déclarée.
- Le dépôt de destination ne présentait aucune référence Git avant l’import.

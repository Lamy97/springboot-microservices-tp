# Spring Boot Microservices TP

Ce dépôt contient un projet Maven multi-module didactique avec 3 modules : `personne-ms`, `tp-ms`, et `runner-ms`.

- `personne-ms` : expose une API REST basique pour gérer des personnes (stockage en mémoire).
- `tp-ms` : expose un endpoint de test `/tp/`.
- `runner-ms` : configuration Swagger/OpenAPI et propriétés (port 8082). Doit agir comme module de démarrage.

Remarques importantes :
- Le projet contient les controllers et services annotés Spring, mais il manque une classe `@SpringBootApplication` pour démarrer le serveur web.
- La méthode de suppression dans `personne-ms` contient un bug qui empêche la suppression effective d'une personne.

Comment builder :

```bash
mvn clean package
```

Pour rendre ce projet exécutable il est nécessaire d'ajouter une classe principale Spring Boot (par exemple dans `runner-ms`) et d'ajouter le plugin `spring-boot-maven-plugin`.



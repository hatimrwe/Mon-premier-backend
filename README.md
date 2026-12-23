# Mon premier backend (Java / Maven)

Serveur HTTP léger développé en **Java** avec **Maven** dans le cadre de ma formation en **Techniques de l'informatique**. Ce projet met en place les bases d'un backend REST sans framework externe en utilisant `com.sun.net.httpserver.HttpServer` pour gérer des hackathons, équipes et étudiants.

## Fonctionnalités & Routes

Le serveur écoute sur le port **`8000`** et expose les routes suivantes :

| Route | Contrôleur | Description |
| --- | --- | --- |
| `/accueil` | `App` | Page d'accueil du serveur HTTP |
| `/hackathons` | `ControleurHackathon` | Gestion des hackathons et équipes |
| `/etudiants` | `ControleurEtudiant` | Gestion des étudiants |

## Structure du projet

```text
un-premier-backend/
├── pom.xml
└── src/
    ├── main/java/cal/info/
    │   ├── App.java                 # Point d'entrée et configuration du serveur HTTP (port 8000)
    │   ├── ControleurHackathon.java # Gestionnaire de la route /hackathons
    │   ├── ControleurEtudiant.java  # Gestionnaire de la route /etudiants
    │   ├── GestionHackathon.java    # Logique métier
    │   ├── Hackathon.java           # Modèle Hackathon
    │   ├── Equipe.java              # Modèle Équipe
    │   └── Etudiant.java            # Modèle Étudiant
    └── test/java/cal/info/
        └── AppTest.java
```

## Démarrage rapide

### Prérequis
- **JDK 11+**
- **Apache Maven**

### Compilation et exécution

```bash
cd un-premier-backend
mvn compile
mvn exec:java -Dexec.mainClass="cal.info.App"
```

Une fois démarré, le serveur est accessible sur `http://localhost:8000/accueil`.

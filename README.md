# Task Manager - Mini-projet DevSecOps

Application REST simple de gestion des tâches (Java 17, Spring Boot 3, Maven, base H2 en mémoire)
avec une chaîne CI/CD sécurisée : GitHub -> Jenkins -> SonarQube -> Dependency-Check -> Docker -> Trivy -> Docker Hub -> Minikube -> OWASP ZAP.

## API

|Méthode|URL|Description|
|-|-|-|
|GET|/api/tasks|Lister les tâches|
|GET|/api/tasks/{id}|Détail d'une tâche|
|POST|/api/tasks|Créer une tâche|
|PUT|/api/tasks/{id}|Modifier / terminer une tâche|
|DELETE|/api/tasks/{id}|Supprimer une tâche|
|GET|/actuator/health|État de l'application|

Interface web minimale : http://localhost:8085/

## Prérequis

Java 17, Maven, Docker, kubectl, Minikube, Jenkins, SonarQube, Trivy.

## Exécution locale

&#x20;   mvn clean verify
    java -jar target/task-manager-1.0.0.jar


## Docker

&#x20;   docker build -t TON\_USER/task-manager:1.0 .
    docker run -d -p 8085:8085 TON\_USER/task-manager:1.0


## Kubernetes (Minikube)

&#x20;   sed "s|IMAGE\_PLACEHOLDER|TON\_USER/task-manager:1.0|" k8s/deployment.yaml | kubectl apply -f -
    kubectl apply -f k8s/service.yaml
    curl http://$(minikube ip):30080/api/tasks


## Pipeline

Voir le `Jenkinsfile` (à compléter : architecture, captures, politique HIGH/CRITICAL).


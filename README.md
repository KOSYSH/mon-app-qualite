# Lab 7 — Analyse de la qualité avec SonarQube

## Démarrer SonarQube

![Configuration du conteneur SonarQube](captures/01-compose.png)

Le fichier Compose configure SonarQube sur le port 9000.

![Conteneur et statut SonarQube dans le terminal de VS Code](captures/02-demarrage.png)

Sur ce poste, Podman Compose démarre le conteneur. SonarQube répond avec le statut `UP`.

![Page de connexion de SonarQube](captures/03-connexion.png)

L’interface SonarQube est accessible en local.

![Projet Mon Application Qualité dans SonarQube](captures/04-projet.png)

Le projet `mon-app-qualite` reçoit les résultats de l’analyse.

![Jeton de projet dans SonarQube](captures/05-jeton.png)

Le jeton `token-ci-pipeline` sert à envoyer les analyses locales.

## Préparer et analyser l’application Java

![Sources et tests du projet Maven](captures/06-projet-java.png)

Le projet Maven sépare le code Java et les tests dans deux dossiers.

![Configuration de SonarScanner](captures/06-configuration.png)

SonarScanner utilise la clé du projet et les dossiers des sources, des tests et des classes compilées.

![Maven et SonarScanner dans VS Code](captures/07-outils.png)

Java, Maven et SonarScanner sont disponibles.

![Compilation et test Java dans VS Code](captures/08-compilation.png)

Maven compile l’application, exécute le test et produit le rapport JaCoCo.

![Analyse locale réussie dans VS Code](captures/09-analyse-locale.png)

Le scanner envoie le rapport à SonarQube et affiche le lien du projet.

![Indicateurs avant les défauts dans SonarQube](captures/10-indicateurs.png)

Avant les modifications volontaires, le seuil de qualité est validé et le nouveau code compte zéro problème.

![Conditions du seuil de qualité Sonar way](captures/11-quality-gate.png)

Le seuil de qualité Sonar way vérifie les problèmes, la couverture et les duplications sur le nouveau code.

## Exécuter l’analyse dans GitHub Actions

![Configuration du workflow SonarQube sur GitHub](captures/12-workflow.png)

Le workflow compile le projet et lance SonarQube. Sur GitHub Actions, le runner utilise son propre jeton d’analyse. Le workflow prévoit aussi le secret `SONAR_TOKEN` pour une instance configurée.

![Analyse SonarQube exécutée dans GitHub Actions](captures/13-actions.png)

Le journal du runner confirme que le scanner a envoyé le rapport.

## Introduire les défauts demandés

![Exemples de défauts ajoutés dans App.java](captures/14-exemples-java.png)

Le code ajoute une division par zéro, un mot de passe fictif en clair et des variables inutilisées.

![Problèmes détectés dans le code Java](captures/14-problemes.png)

Le profil Java par défaut signale le mot de passe fictif en clair.

![Indicateurs SonarQube après les défauts](captures/15-apres-defauts.png)

Le seuil de qualité échoue et la couverture passe de 77,8 % à 25,0 %.

![Exécution GitHub Actions après le push des défauts](captures/16-actions-defauts.png)

Le push du code modifié déclenche une nouvelle analyse dans GitHub Actions.

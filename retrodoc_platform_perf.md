---
title: Retrodocumentation de la plateforme JMeter ETNIC
author: J.MOLIERE
date: 2026/11/30
---

# Documentation de la plateforme de performance ETNIC

## Vue generale

La figure ci-dessous recense les composantes de la plateforme de tests ETNIC.

![plateforme perf ETNIC](overview.png)


## Interactions entre composants
La figure ci-dessous montre les interactions entre les diverses composantes de
cette plateforme intervenant lors de l'execution d'un test de performance [^1].
[^1] ceci excluant les composants en charge de l'observabilite

![interactions pendant execution d'un tir](perf_testing_seq.png)

### Collecte des informations necessaires a un run

Une  fois connecte a la plateforme Jenkins cf image suivante

![Liste des projets Jenkins](jenkins_main.png)

Nous devons selectionner et configurer un run comme le montre la figure suivante

![Parametres d'un build](project_form.png)


!!! Ou est stockee la definition du projet et du formulaire?

### Execution du run

JMeter est lance via un batch stocke comme le fichier **.jmx** necessaire a Jmeter dans le repository Gitlab
associe au projet Jenkins.
Cf image ci dessous pour le projet SIPAR

![Gitlab projet](project_repo.png)


!!!  Detailler le passage des parametres


!!! Detailler le stockage des donnees et envoi des  rapports

## Limitations actuelles de la plateforme

### Redondance des fichiers

Il est actuellement complexe de comprendre quel  fichier est la **golden source** devant la multiplication du nombre de copies.
Le fait d'utiliser la  machine de load comme serveur et poste de travail n'aide pas en cela.
Il conviendrait de ne l'utiliser qu'en machine serveur :
- Jenkins
- workspaces Jenkins
- Influx et sa  base de donnees
- binaires JMeter

Et donc  ne pas avoir de projets JMeter sur cette machine (puisque le serveur va les chercher sur gitlab) et stocker les resultats sur un
disque partage ouvert a tous.


### Limitations CPU
Avec une seule machine jouant de nombreux roles a savoir:
- serveur Jenkins
- jmeter
- collecte influx
- poste de travail

la plateforme actuelle ne peut pretendre a delivrer de tres fortes charges pour certaines applications le necessitant (portail avec les formations IA par exemple). 
Ce type de profils  de charge necessiterait de multiples injecteurs dedies , la  plateforme actuelle est batie pour n'en accueillir qu'un (un injecteur co-localise avec les limitations inherentes en termes deCPU, nombre de processus,charge reseau).

### Reutilisation 
La structuration du formulaire Jenkins permettant de lancer les executions melange divers themes:
- le scenario a jouer
- le parametrage du scenario (profils utilisateurs a utiliser)
- le profil de charge (long ou court, ramp up, virtual users)

et ce sans permettre le referencement de profils existants.
Ce manque de separation nuit gravement au lancement par des profils non techniques.

Il  faudrait etablir des refentiels (catalogue de profil de test et autres) permettant de choisir et non d'entrer des donnees.
Ces referentiels pourraient etre stockes dans une base interne ou dans un repository git.

**Il s'agit la de simplifier l'usage et de creer au fil de l'eau un catalogue de profils techniques reutilisables.**

### Historisation

L'historisation actuelle se limite a des numeros de build incrementaux sans aucune possibilite de revenir a un run avec un profil 
clair et intelligible pour une version applicative donnee.

**Actuellement la version applicative utilisee pour un run n'est pas stockee, idealement on devrait referencer le depot ETNIC d'artefacts et deployer un artefact donne et non simplement pointer vers la version  deployee**.
**Dans un tel contexte nous comparons des carottes et des haricots**

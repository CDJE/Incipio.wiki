Ce document est un draft des objectifs, choix et conventions de ce projet.

# Introduction

Ce project a pour vocation de développer un ERP pour Junior-Entreprise, membre ou non de la CNJE. Il est Open Source et toute contribution est la bienvenue.

# Versioning

Le projet va suivre le process de GitFlow :
* [Article DataSift](https://datasift.github.io/gitflow/Versioning.html)
* [Article de Vincent Driessen](http://nvie.com/posts/a-successful-git-branching-model/)

# Process de développement

Les features sont proposées via l'[issue tracker GitHub](https://github.com/CDJE/Incipio/issues). Une fois une feature approuvée avec les spécifications définies, elles seront placée dans le backlog avec un ordre de d'importance ainsi que le temps de développement requis.

Le développement se déroulera par sprints de 3 semaines et chaque version mineure sera livrées tous les 3 mois. Le suivi de développement est réalisé avec une [board Waffle](https://waffle.io/CDJE/Incipio).

`TODO` : gestion des branches

# Choix des technologies

## Technologies
### Backend

Application [Symfony2](http://symfony.com/) avec :
* L'ORM [Doctrine](http://www.doctrine-project.org/)
* Une base de donnée [MySQL](https://www.mysql.fr/)
* Une base de donnée [Redis](http://redis.io/) utilisé pour le cache
* Le moteur de template [Twig](http://twig.sensiolabs.org/)
* Hypermedia REST API avec [JSON-LD](http://json-ld.org/) et [Hydra](hydra-cg.com)
* [PHPSpec](http://www.phpspec.net/en/latest/) et [Behat](http://docs.behat.org/en/v2.5/) pour les tests unitaires et fonctionnels

### FrontEnd

* Framework JavaScript [AngularJS](https://angularjs.org/)
* [TypeScript](http://www.typescriptlang.org/) pour le JavaScript

### Intégration continue

* [Travis CI](https://travis-ci.com/)

### Développement & Déploiement

* [Ansible](http://www.ansible.com/home)
* [Docker](https://www.docker.com/)

### Workflow

## Architecture

API First et TDD
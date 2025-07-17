# THEORIE ET PRATIQUE DU TEST LOGICIEL
VH: 40H (CMI: 20, TD: 10, TP:10)

## Objectifs du l'unité d'enseignement
- Comprendre les concetps fondamentaux du test logiciel et son importance
- Apprehender l'utilisation des outils de test
- Intégrer les tests dans le processus de developpement

## Plan 
- Chapitre I: Introduction au test logiciel
- Chapitre II: Classification et types de tests
- Chapitre III: Automatisation des Tests
- Chapitre IV: Projet Pratique

## Bibliographie
- Bernard Homès, Fundamentals of Software Testing, Hoboken, Wiley-ISTE, 2024
- Panagiotis Leloudas, Software Testing Strategies, BPG Publications, India, 2025
- Rainier Sarabia, Test-Driven Development with PHP 8, BIRMINGHAM—MUMBAI, Packt, 2023
- Geoff Thompson et al., Software Testing - An ISTQB-BCS Certified Tester Foundation Level guide (CTFL v4.0), Fifth edition, BCS Learning and Development Ltd, 2024.

## Chap I: Introduction au test logiciel

### Context

Les nouvelles installations de logiciels sont souvent en deçà des attentes. Pourquoi cela ?
Il n’existe pas une seule cause qu’il suffirait de corriger pour résoudre le problème, mais un facteur important qui y contribue est l’insuffisance des tests auxquels les applications logicielles sont soumises.

Les tests logiciels peuvent être simples, mais ils constituent une discipline rarement appliquée avec la rigueur nécessaire pour garantir la fiabilité du logiciel livré. Les tests représentent un coût important, que ce soit en effort humain ou en technologies permettant d'amplifier cet effort, et ils sont rarement mis en œuvre à un niveau suffisant pour assurer que le logiciel fonctionnera de manière efficace, efficiente, voire simplement correcte.

### Définition et objectifs du test logiciel

#### Définitions

**Test logiciel**

Le **test logiciel** est un processus systématique visant à évaluer la qualité d'un système ou d'une application en vérifiant qu'il répond aux exigences fonctionnelles et non fonctionnelles définies, et en détectant d'éventuels défauts (bugs).

**Vérification et validation**

- **Vérification** : confirmation que les exigences spécifiées ont bien été respectées, sur la base de preuves objectives (observations, mesures, tests, etc.). Elle répond à la question :
👉 « Avons-nous produit ce qui est spécifié ? »
- **Validation** : confirmation que le produit respecte les exigences pour un usage prévu, à l’aide de preuves objectives également. Elle répond à la question :
👉 « Avons-nous construit le bon produit ? »

Ces deux notions sont complémentaires mais différentes. Elles impliquent des approches de test distinctes et influencent la nature des preuves que les testeurs doivent fournir.



#### Objectifs du test logiciel

1. **Détecter les bugs** (Identifier les erreurs de code, les incohérences, ou les écarts par rapport aux attentes) 
2. **Garantir la qualité** (S’assurer que le logiciel est fiable, performant, sécurisé et facile à utiliser)
3. **Éviter des dysfonctionnements coûteux en production** (ex.: bug bloquant dans un site e-commerce).
4. **Valider la conformité** (Vérifier que le logiciel respecte les normes)
5. **Améliorer la confiance** : Donner aux parties prenantes (clients, équipes) l’assurance que le logiciel fonctionne comme prévu.

> Citation: Le rôle des tests n’est pas de prouver l’absence de bugs, mais de réduire leur probabilité.

#### Quand faire le test

Une chose est certaine : pour espérer détecter efficacement les erreurs, les tests doivent débuter dès les premières étapes du développement, c’est-à-dire dès l’apparition potentielle des premières fautes. Plus on attend, plus les erreurs sont coûteuses à corriger. C’est dans cette optique que s’inscrit le développement dirigé par les tests (TDD), une approche qui consiste à écrire les tests avant même de coder les fonctionnalités. Bien qu’il ne s’agisse pas d’une solution universelle, le TDD encourage une rigueur continue et permet de mieux anticiper les défaillances. Les tests ne doivent donc pas être considérés comme une étape finale, mais comme un fil conducteur tout au long du cycle de développement, jusqu’à ce que l’on ait acquis une confiance suffisante dans la stabilité et la fiabilité du système.

**Les tests précoces permettent d’économiser du temps et de l’argent.**

Plus les erreurs sont détectées tôt dans le cycle de développement, moins elles sont coûteuses à corriger. Identifier un défaut lors de la phase de conception ou de développement évite qu’il ne se propage dans les étapes suivantes, où ses conséquences peuvent devenir beaucoup plus graves et complexes à résoudre.

Des études ont été menées sur l’impact des erreurs en fonction des différentes phases du cycle de développement logiciel. Bien qu’il soit difficile d’attribuer des chiffres précis au coût relatif de la détection des défauts à chaque étape du SDLC (Software Development Life Cycle), le tableau 1.1 permet de prendre conscience de l’ampleur du phénomène.

Ce phénomène est connu sous le nom de **modèle d’escalade des coûts** (cost escalation model).

| **Phase de détection de l'erreur**     | **Coût relatif de correction** |
|----------------------------------------|-------------------------------:|
| Spécifications / Exigences             | $1                             |
| Codage                                 | $10                            |
| Tests unitaires / de programme         | $100                           |
| Tests système                          | $1,000                         |
| Tests d'acceptation utilisateur (UAT)  | $10,000                        |
| En production (exploitation réelle)    | $100,000                       |

Ce tableau montre que plus l’erreur est découverte tard, plus elle coûte cher à corriger illustrant parfaitement l’intérêt stratégique des tests précoces et continus.

Voici un diagramme qui illustre cette idée:

<img width="1401" height="793" alt="error_temps_cout" src="https://github.com/user-attachments/assets/a53d2de4-49b0-4cd6-ae53-64dfb3ef53ef" />

#### Importance du test logiciel rigoureux

Avant d’aller plus loin, rappelons-nous l’importance du sujet que nous abordons. Un logiciel défectueux peut avoir des conséquences graves, voire dramatiques :

**Pour les personnes** : par exemple, un logiciel erroné peut provoquer un crash d’avion entraînant la mort de passagers, ou encore la défaillance d’un système de maintien en vie dans un hôpital.

**Pour les entreprises** : des erreurs de facturation peuvent entraîner des pertes financières importantes, voire une perte de clients.

**Pour l’environnement** : un défaut logiciel peut provoquer le rejet accidentel de produits chimiques ou de radiations dans l’atmosphère.

Dans certains cas, les défaillances logicielles peuvent causer ces trois types de dommages en même temps. Le scénario d’un train transportant des déchets nucléaires et impliqué dans un accident a déjà été envisagé pour renforcer la confiance du public dans la sécurité de ce mode de transport. Un échec du système embarqué du train ou du système de signalisation ferroviaire pourrait avoir des conséquences catastrophiques. Ce type de situation reste peu probable — espérons-le — mais il reste envisageable en cas de défaillance logicielle.

Les conséquences possibles d’une telle défaillance incluent :

- des pertes financières ;
- une perte de temps ;
- une atteinte à la réputation d’une entreprise ;
- des blessures ;
- voire des pertes humaines.

> C’est pourquoi le **test logiciel rigoureux** n’est **pas un luxe**, mais une **nécessité**.

#### Autres concepts

**Test et déboggage**

Les tests ont pour objectif de détecter les problèmes, qu’il s’agisse de défauts (erreurs dans le code) ou de défaillances (comportements incorrects du logiciel). Ils permettent de mettre en évidence les conséquences inattendues de certaines implémentations.

Le débogage, quant à lui, consiste à analyser et corriger les causes de ces anomalies. C’est l’étape qui suit naturellement la détection : une fois le problème identifié grâce aux tests, le débogage permet de le localiser précisément dans le code et d’y remédier.

**Principes du Test Logiciel**

Les principes fondamentaux du test logiciel ont été définis par l'ISTQB (Comité international de qualification du test logiciel) pour guider les pratiques de test. Voici les **sept** principes clés :

**Les tests ne peuvent pas prouver l'absence de défauts** : Les tests peuvent prouver la présence de défauts, mais ils ne peuvent pas garantir qu'il n'y a aucun bug dans l'application. Il est donc inévitable qu’une application récemment développée puisse encore contenir des erreurs malgré les tests. 

**Tests exhaustifs impossibles** : Tester tous les chemins possibles d'une application est souvent impossible en raison des contraintes de temps, de budget et de ressources. Il est donc judicieux d’élaborer une stratégie de test qui permette de prioriser et de concentrer les efforts de test sur les sections de l’application les plus complexes, celles qui sont susceptibles de renfermer le plus d’erreurs critiques. 

**Commencer les tests tôt** : Les activités de test doivent commencer dès le début du cycle de développement pour identifier les problèmes rapidement et réduire les coûts de résolution.

**Effort de test proportionnel à la densité des défauts** : L'effort de test doit être ajusté en fonction de la densité des défauts prévus et constatés dans les différents modules. La cause d’un bug peut avoir de multiples répercussions sur plusieurs endroits où ce code est appelé, généralement dans une partie précise de l’application, notamment celles qui contiennent beaucoup de code ou celles qui ont été changés peu de temps auparavant.

**Paradoxe du pesticide** : Les mêmes tests répétés peuvent devenir inefficaces pour découvrir de nouveaux défauts, nécessitant une révision et une diversification des scénarios de test.

**Stratégie de test dépendante du contexte** : Les tests doivent être adaptés au contexte spécifique de l'application, y compris les utilisateurs, la technologie, la criticité du logiciel, et d'autres facteurs.

**Test et satisfaction des utilisateurs** : Même avec une stratégie de test rigoureuse, il est impossible d'assurer qu'un logiciel est sans défaut. Les tests doivent viser à **satisfaire les besoins et les attentes des utilisateurs**.

Ces principes sont essentiels pour comprendre et appliquer efficacement les meilleures pratiques en matière de test logiciel.



### Activités liées au test et rôles

Les tests ne se limitent pas à l’exécution d’un logiciel dans le but d’y détecter des défaillances : ils impliquent également une planification rigoureuse (planning), la définition d’objectifs (goal definition), l’identification des conditions de test (test conditions identification), la création des données de test (test data creation), l’établissement des critères d’entrée et de sortie (entry and exit criteria), la mise en place des environnements de test (test environments setup), et bien sûr, le pilotage de l’ensemble de ces activités (test activities control).

![fundamental_test_process](https://github.com/user-attachments/assets/d84bcd63-b999-4141-bce6-486427aac428)

Ces activités sont regroupées en plusieurs processus fondamentaux majeurs :

- la planification des tests (test planning) ;

- la surveillance et le pilotage des activités de test (test monitoring and control of the test activities) ;

- l’analyse des produits de travail et la création des conditions de test (analysis of work products and creation of test conditions) ;

- la conception des conditions et des cas de test (design of test conditions and test cases) ;

- l’implémentation des cas de test — manuelle ou automatisée — dans l’environnement de test (implementation of test cases – manual or automated – in the test environment) ;

- l’exécution des tests, l’évaluation des critères de sortie et la production des rapports de test (execution of tests, evaluation of exit criteria and production of test reports) ;

- les activités de clôture des tests (test completion activities).


### Les différents types de tests logiciels

#### Tests manuels ou automatisés ?

À un niveau supérieur, nous devons faire la distinction entre les tests manuels et les tests automatisés. Les tests manuels sont effectués en personne, en cliquant dans l'application, ou en interagissant avec le logiciel et les API avec les outils appropriés. Cette méthode est très coûteuse, car il faut quelqu'un pour configurer un environnement et exécuter les tests, et elle peut être sujette à l'erreur humaine, car le testeur peut faire des fautes de frappe ou omettre des étapes dans le script de test.

Les tests automatisés, d'autre part, sont effectués par une machine qui exécute un script de test programmé à l'avance. Ces tests peuvent énormément varier en termes de complexité, de la vérification d'une seule méthode dans une classe jusqu'à s'assurer que l'exécution d'une séquence d'actions complexes dans l'interface utilisateur mène aux mêmes résultats. Cette méthode est beaucoup plus robuste et fiable que les tests manuels, mais la qualité de vos tests automatisés dépend de la qualité de vos scripts de test. 

#### Types de tests

##### 1. Tests STATIQUES

Les tests statiques, contrairement aux tests dynamiques qui nécessitent l'exécution du code, consistent à analyser le code source sans le compiler ni l'exécuter. Ils comprennent principalement la revue de code (code review), l'analyse statique avec des outils comme PHPStan ou PHPLinter (php code sniffer, phpcs et phpstan) pour PHP, et la vérification de la conformité aux standards (comme avec PHP_CodeSniffer). Ces méthodes permettent de détecter précocement des problèmes de qualité, des vulnérabilités de sécurité, des violations de conventions de codage ou des erreurs potentielles, tout en améliorant la maintenabilité du code. Les tests statiques constituent une première ligne de défense essentielle avant même l'exécution des autres tests.

##### 2. Tests unitaires

Les tests unitaires sont de très bas niveau, près de la source de votre application. Ils consistent à tester les méthodes et fonctions individuelles des classes, des composants ou des modules utilisés par votre logiciel. Les tests unitaires sont en général assez bon marché à automatiser et peuvent être exécutés très rapidement par un serveur d'intégration continue.

##### 3. Tests d'intégration

Les tests d'intégration vérifient que les différents modules ou services utilisés par votre application fonctionnent bien ensemble. Par exemple, ils peuvent tester l'interaction avec la base de données ou s'assurer que les microservices fonctionnent ensemble comme prévu. Ces types de tests sont plus coûteux à exécuter, car ils nécessitent que plusieurs parties de l'application soient fonctionnelles.

##### 4. Tests fonctionnels

Les tests fonctionnels se concentrent sur les exigences métier d'une application. Ils vérifient uniquement la sortie d'une action et non les états intermédiaires du système lors de l'exécution de cette action.

Il y a parfois une certaine confusion entre les tests d'intégration et les tests fonctionnels, car ils nécessitent tous les deux plusieurs composants pour interagir. La différence réside dans le fait qu'un test d'intégration peut simplement vérifier que vous pouvez interroger la base de données, tandis qu'un test fonctionnel s'attend à obtenir une valeur spécifique de la base de données, telle que définie par les exigences du produit.

##### 5. Tests de bout en bout

Les tests de bout en bout reproduisent le comportement d'un utilisateur avec le logiciel dans un environnement applicatif complet. Ils vérifient que les différents flux d'utilisateurs fonctionnent comme prévu et peuvent être aussi simples que le chargement d'une page Web ou la connexion. Des scénarios beaucoup plus complexes peuvent aussi vérifier les notifications par e-mail, les paiements en ligne, etc.

Les tests de bout en bout sont très utiles, mais ils sont coûteux à réaliser et peuvent être difficiles à gérer lorsqu'ils sont automatisés. Il est recommandé d'avoir quelques tests clés de bout en bout et de s'appuyer davantage sur des tests de niveau inférieur (tests unitaires et d'intégration) pour être en mesure d'identifier rapidement les changements de dernière minute.

##### 6. Tests d'acceptation

Les tests d'acceptation sont des tests formels exécutés pour vérifier si un système répond à ses exigences métier. Ils nécessitent que l'application soit entièrement opérationnelle et se concentrent sur la simulation du comportement des utilisateurs. Ils peuvent aussi aller plus loin, et mesurer la performance du système et rejeter les changements si certains objectifs ne sont pas atteints.

##### 7. Tests de performance

Les tests de performance évaluent les performances d'un système sous une charge de travail spécifique. Ces tests permettent de mesurer la fiabilité, la vitesse, l'évolutivité et la réactivité d'une application. Par exemple, un test de performance peut observer les temps de réponse lors de l'exécution d'un nombre important de demandes ou déterminer le comportement du système face à une quantité élevée de données. Il peut déterminer si une application répond aux exigences de performances, localiser les goulots d'étranglement, mesurer la stabilité pendant les pics de trafic, et plus encore.

##### 8. Smoke tests

Les smoke tests sont des tests simples qui vérifient le fonctionnement de base d'une application. Ils sont conçus pour être rapides à exécuter, et leur but est de vous donner l'assurance que les caractéristiques principales de votre système fonctionnent comme prévu.

Les « smoke tests » peuvent être utiles juste après la création d'un build afin de décider si vous pouvez exécuter des tests plus coûteux. Ils peuvent également être utiles après un déploiement afin de vous assurer que l'application s'exécute correctement dans l'environnement nouvellement déployé.

##### 9. Tests de régression

Les tests de régression permettent de vérifier si les nouvelles fonctionnalités cassent ou dégradent les fonctionnalités. Les tests d'intégrité peuvent servir à vérifier les menus, les fonctions et les commandes au niveau de la surface, lorsque le temps manque pour effectuer un test de régression complet.



# Composer

Site officiel: [https://getcomposer.org/](https://getcomposer.org/)

## Introduction 

Composer est un outil de gestion des dépendances en PHP. Il vous permet de déclarer les bibliothèques dont dépend votre projet et de les gérer (installer/mettre à jour) pour vous.

## Installation de Composer

### Sur Linux

1. Télécharger le fichier exécutable de composer

```
wget https://getcomposer.org/installer
```
2. Exécuter ce fichier avec la commande

```
php ./installer
```

### Sur Windows

Télécharger le fichier executable [https://getcomposer.org/Composer-Setup.exe](https://getcomposer.org/Composer-Setup.exe
)

### Vérification de la version installé

Linux

```
php composer.phar -v
```

Windows

```
C:\Users\username>composer -V
```

## Gestion des dépendances

Composer n'est pas un gestionnaire de paquets au même titre que Yum ou Apt. Certes, il gère les paquets ou bibliothèques, mais il les gère projet par projet, en les installant dans un répertoire (par exemple vendor) à l'intérieur de votre projet. Par défaut, il n'installe rien globalement. Il s'agit donc d'un gestionnaire de dépendances.

À supposer que :
1. Vous avez un projet qui dépend d’un certain nombre de bibliothèques.
2. Certaines de ces bibliothèques dépendent d’autres bibliothèques.

Composer :
1. Vous permet de déclarer les bibliothèques dont vous dépendez.
2. Détermine quelles versions de quels packages peuvent et doivent être installées, et les installe (ce qui signifie qu'il les télécharge dans votre projet).
3. Vous pouvez mettre à jour toutes vos dépendances en une seule commande.

## Utilisation de base

### composer.json: Configuration du projet

Pour commencer à utiliser **Composer** dans votre projet, il vous suffit de créer un fichier composer.json. Ce fichier décrit les dépendances de votre projet et peut contenir d'autres métadonnées. Il doit généralement se trouver dans le répertoire racine de votre projet. 

### le mot clé *require*

La première chose à spécifier dans le fichier composer.json est la clé **require**. Vous indiquez à Composer de quels packages dépend votre projet.

```
{
    "require": {
        "monolog/monolog": "2.0.*"
    }
}
```

Comme illustré, **require** utilise un objet associant les noms des paquets (comme monolog/monolog) à leurs contraintes de version (par exemple 1.0.*).

Composer s'appuie sur ces informations pour trouver les fichiers correspondants dans les dépôts de paquets configurés (via la clé *repositories*), ou sur Packagist.org, le dépôt par défaut.

Dans l'exemple donné, puisque aucun dépôt personnalisé n'est déclaré dans composer.json, Composer suppose que monolog/monolog est disponible sur [Packagist.org](https://packagist.org).

### Noms des packages

Le nom du paquet est composé du nom du fournisseur et du nom du projet. Ces noms sont souvent identiques ; le nom du fournisseur sert uniquement à éviter les conflits de noms. Par exemple, il permet à deux personnes différentes de créer une bibliothèque nommée json. L'une peut être nommée , `igorw/json` tandis que l'autre `seldaek/json`.

### Installation des dépendances

Pour installer initialement les dépendances définies pour votre projet, vous devez exécuter la commande `update`.

```
php composer.phar update
```
Cela obligera Composer à faire deux choses :
- Elle résout toutes les dépendances répertoriées dans votre fichier composer.json et écrit tous les packages et leurs versions exactes dans le fichier composer.lock, verrouillant le projet sur ces versions spécifiques. Vous devez valider le fichier composer.lock dans le dépôt de votre projet afin que tous les collaborateurs du projet soient verrouillés sur les mêmes versions des dépendances. C'est le rôle principal de la commande `update`.
- La commande est ensuite exécutée implicitement est `install`. Les fichiers des dépendances sont alors téléchargés dans le répertoire **vendor** de votre projet (ce répertoire vendor est l'emplacement habituel pour tout code tiers d'un projet). Dans notre exemple ci-dessus, les fichiers sources de Monolog se trouveraient dans vendor/monolog/monolog/. Monolog ayant une dépendance sur psr/log, les fichiers de ce package se trouvent également dans vendor/.

### Installation à partir de composer.lock

S'il existe déjà un fichier *composer.lock* dans le dossier du projet, cela signifie que vous avez déjà exécuté la commande `update` ou que quelqu'un d'autre sur le projet l'a exécuté et a validé le fichier *composer.lock* dans le projet (ce qui est bien).

Quoi qu'il en soit, l'exécution de la commande `install` lorsqu'un fichier *composer.lock* est présent résout et installe toutes les dépendances listées dans *composer.json*, mais Composer utilise les versions exactes listées dans *composer.lock* afin de garantir la cohérence des versions des packages pour tous les utilisateurs de votre projet. Ainsi, vous disposerez de toutes les dépendances requises par votre fichier composer.json, mais elles ne seront peut-être pas toutes aux dernières versions disponibles (certaines des dépendances listées dans le fichier *composer.lock* peuvent avoir publié des versions plus récentes depuis sa création). Ceci est intentionnel, afin d'éviter que votre projet ne soit interrompu par des modifications inattendues des dépendances.

Ainsi, après avoir récupéré les nouvelles modifications de votre référentiel, il est recommandé d'exécuter un `composer install` pour vous assurer que le répertoire du fournisseur est synchronisé avec votre fichier `composer.lock`.

```
php composer.phar install
```

Il est aussi possible d'installer directement un package en *ligne de commande* et composer se chargera de l'ajouter dans le fichier composer.lock automatiquement. Exemple d'installation du package 

```
./composer.phar require "squizlabs/php_codesniffer=*"
```

### require vs require-dev

- require : Liste les dépendances essentielles au fonctionnement de l'application en production.
- require-dev : Liste les dépendances utiles uniquement en développement (tests, qualité de code, outils CLI).

#### Quand utiliser require ou require-dev ?

Le choix entre require et require-dev dépend de l’utilité du package dans le cycle de vie de votre application. Voici comment bien les distinguer :

1.  Utilisez `require` pour les dépendances indispensables en production

Cette section doit contenir toutes les librairies et extensions nécessaires au bon fonctionnement de votre application en environnement réel. Par exemple :
- Les frameworks (Laravel, Symfony, etc.)
- Les drivers de base de données (MySQL, PostgreSQL, Redis)
- Les librairies tierces critiques (Guzzle pour les requêtes HTTP, Monolog pour les logs)
- Les extensions PHP obligatoires (ext-json, ext-pdo, etc.)

Si votre application ne peut pas s’exécuter sans un package, il doit figurer dans require.

2. Utilisez `require-dev` pour les outils de développement et de test

Cette section regroupe les dépendances utiles uniquement pendant le développement, mais qui ne doivent pas être déployées en production. Par exemple :

- Les outils de tests (PHPUnit, Pest)
- Les analyseurs de code statique (PHPStan, Psalm)
- Les formateurs et linters (PHP_CodeSniffer, PHP-CS-Fixer)
- Les outils de débogage (Laravel Telescope, Symfony VarDumper)
- Les générateurs de documentation (PHPDocumentor)

Ces packages aident à améliorer la qualité du code, mais ne sont pas nécessaires une fois l’application déployée.

**Bonnes pratiques**

- En production, toujours utiliser:

  ```
  php composer.phar install --no-dev  # Ignore require-dev
  ```
  
- En développement, installer tout:

  ```
  php composer.phar install
  ```

**Exemple de contenu du fichier *composer.json* avec cette séparation:

```
{
    "require": {
        "laravel/framework": "^10.0",
        "guzzlehttp/guzzle": "^7.0"
    },
    "require-dev": {
        "phpunit/phpunit": "^10.0",
        "squizlabs/php_codesniffer": "^3.0"
    }
}
```

### Mise à jour des dépendances vers leurs dernières versions

Comme mentionné précédemment, le fichier *composer.lock* vous empêche d'obtenir automatiquement les dernières versions de vos dépendances. Pour les mettre à jour, utilisez la commande `update` . Cela récupérera les dernières versions correspondantes (selon votre fichier composer.json) et mettra à jour le fichier de verrouillage avec les nouvelles versions.

```
php composer.phar update
```
Si vous souhaitez uniquement installer, mettre à niveau ou supprimer une dépendance, vous pouvez la lister explicitement comme argument :

```
php composer.phar update monolog/monolog [...]
```

### Chargement automatique

Pour les bibliothèques spécifiant des informations de chargement automatique, Composer génère un fichier `vendor/autoload.php`. Vous pouvez inclure ce fichier et commencer à utiliser les classes fournies par ces bibliothèques sans effort supplémentaire :

```
require __DIR__ . '/vendor/autoload.php';

$log = new Monolog\Logger('name');
$log->pushHandler(new Monolog\Handler\StreamHandler('app.log', Monolog\Logger::WARNING));
$log->warning('Foo');
```

Vous pouvez même ajouter votre propre code au chargeur automatique en ajoutant un champ autoload à *composer.json*.

```
{
    "autoload": {
        "psr-4": {"Acme\\": "src/"}
    }
}
```
Composer enregistrera un chargeur automatique PSR-4 pour l'espace de noms `Acme`.

Après avoir ajouté le champ autoload, vous devez réexécuter cette commande :

```
php composer.phar dump-autoload
```
Cette commande régénérera le fichier *vendor/autoload.php*. 

### Comment désinstaller un package

Pour désinstaller un package on utilise la commande `composer remove`. Cette commande désinstalle le package et le supprime des dépendances du projet. Elle met donc à jour le dossier vendor ainsi que les fichiers composer.json et composer.lock.

**Exemple**

```
php composer.phar remove laravel/sanctum
```

Si certains packages avaient été installés comme dépendances au package supprimé, ils seront également supprimés automatiquement avec celui-ci.

Si on ne souhaite pas que composer.lock soit mise à jour, on utilise l'option `--no-update`.

Une autre possibilité de désinstaller manuellement un package c'est de le supprimer du fichier *composer.json* puis exécuter la commande `composer update`.
 
### Afficher les packages installés

```
php composer.phar show
```

# Static Tests


## PHP_CodeSniffer

GitHub repo: [https://github.com/PHPCSStandards/PHP_CodeSniffer/](https://github.com/PHPCSStandards/PHP_CodeSniffer/)

### Introduction 

PHP_CodeSniffer est un outil de développement essentiel pour les programmeurs PHP qui veulent maintenir un code propre et conforme aux standards.

PHP_CodeSniffer est un ensemble de deux scripts PHP principaux :
1. `phpcs` - Analyse le code PHP, JavaScript et CSS pour détecter les violations de standards de codage
2. `phpcbf` - PHP Code Beautifier and Fixer, qui peut corriger automatiquement de nombreuses violations

### Installation 

Si on utilise composer, on peut installer PHP_CodeSniffer avec la commande suivante

```
composer require --dev "squizlabs/php_codesniffer=*"
```

Ou on peut directement l'inclure dans le fichier composer.json

```
{
    "require-dev": {
        "squizlabs/php_codesniffer": "^3.0"
    }
}
```

Après installation, on sera en mesure d'exécuter phpcs et phpcbf à partir du repertoire vendor/bin

```
./vendor/bin/phpcs -h
./vendor/bin/phpcbf -h
```
Ces commandes affichents la documentation pour chaque outil.

### Usage basic

#### phpcs

Le standard de codage par défaut utilisé par PHP_CodeSniffer est le standard PEAR. Pour vérifier un fichier par rapport au standard PEAR, il suffit de spécifier l'emplacement du fichier. 

##### Vérifier un fichier

Exemple d'utilisation :

```
phpcs chemin/vers/votre/fichier.php
```

##### Vérifier tous les fichiers d'un dossier

Si vous souhaitez vérifier un répertoire entier, vous pouvez spécifier l'emplacement du répertoire au lieu d'un fichier.

Exemple: 

```
phpcs chemin/vers/votre/repertoire/
```

Cela analysera tous les fichiers PHP dans le répertoire et ses sous-répertoires, en signalant les éventuelles violations des normes de codage PEAR.

##### Vérification basée sur un standard

Si vous souhaitez vérifier votre code par rapport au **standard PSR-12**, utilisez l'argument en ligne de commande `--standard` :

```
phpcs --standard=PSR12 chemin/vers/votre/fichier.php
```

Lire les détails sur la documentation officiel des standards [https://www.php-fig.org/psr/](https://www.php-fig.org/psr/)

Nous avons les standards les plus utilisés suivants:
- PSR-1
- PSR-12
- PSR-2
- PEAR

##### Affichage des informations de progression

Par défaut, PHP_CodeSniffer s'exécute silencieusement et n'affiche le rapport d'erreurs et d'avertissements qu'à la fin. Si vous analysez un grand nombre de fichiers, l'attente peut être longue avant de voir les résultats.

Pour suivre l'avancement en temps réel, vous pouvez activer :

1. Mode Progression (-p)

Ce mode affiche un caractère par fichier analysé :
- `.` = Fichier valide (aucune erreur)
- `E` = Erreur(s) détectée(s)
- `W` = Avertissement(s) détecté(s)

Commande

```
phpcs -p --standard=PSR12 chemin/vers/repertoire/
```
Exemple de sortie :

```
...E.W..E
```

2. Mode Verbose (-v)

Ce mode affiche le nom de chaque fichier pendant l'analyse, avec un résumé des problèmes.

Commande:

```
phpcs -v --standard=PSR12 chemin/vers/repertoire/
```

Exemple de sortie :

```
Checking /chemin/fichier1.php [OK]  
Checking /chemin/fichier2.php (ERROR: 2, WARNING: 1)
```

#### Affichage de la liste des standards installés

PHP_CodeSniffer peut afficher la liste des standards de codage installés, ce qui vous permet de spécifier correctement le standard à utiliser pour vos tests. Vous pouvez obtenir cette liste en utilisant l'argument -i en ligne de commande :

```
phpcs -i
```

#### phpcbf

PHP_CodeSniffer peut corriger automatiquement de nombreuses erreurs et avertissements. L'outil PHP Code Beautifier and Fixer (phpcbf) peut être utilisé à la place de phpcs pour générer et appliquer automatiquement ces corrections.

Rapports à l'écran (comme les rapports complets, résumés ou détaillés) affichent le nombre d'erreurs et d'avertissements détectés. Lorsque des problèmes peuvent être corrigés automatiquement par phpcbf, cela est indiqué dans le rapport par des marquages `[x]` :

Exemple de sortie avec la correction automatique possible:

```
$ phpcs /path/to/code/myfile.php

FILE: /path/to/code/myfile.php
--------------------------------------------------------------------------------
FOUND 5 ERRORS AFFECTING 4 LINES
--------------------------------------------------------------------------------
 2 | ERROR | [ ] Missing file doc comment
 3 | ERROR | [x] TRUE, FALSE and NULL must be lowercase; expected "false" but
   |       |     found "FALSE"
 5 | ERROR | [x] Line indented incorrectly; expected at least 4 spaces, found 1
 8 | ERROR | [ ] Missing function doc comment
 8 | ERROR | [ ] Opening brace should be on a new line
--------------------------------------------------------------------------------
PHPCBF CAN FIX THE 2 MARKED SNIFF VIOLATIONS AUTOMATICALLY
--------------------------------------------------------------------------------
```

#### Utilisation de base

```
phpcbf --standard=PSR12 chemin/vers/votre/fichier.php
```

ou pour un répertoire entier: 

```
phpcbf --standard=PSR12 chemin/vers/votre/repertoire/
```
----------------------------------------------------------


## PHPStan

Logo sur le repo:


<img width="600" height="600" alt="phpstan" src="https://github.com/user-attachments/assets/4f5792b5-d9a9-4251-9ced-4503f5a5a6ea" />



PHPStan se concentre sur la détection d'erreurs dans votre code sans avoir besoin de l'exécuter. Il identifie toute une catégorie de bugs avant même que vous n'écriviez des tests pour le code.

### Installation 

Avec composer:

```
composer require --dev phpstan/phpstan
```
ou avec le fichier *composer.json*:

```
{
    "require-dev": {
        "phpstan/phpstan": "^1.0",
    }
}
```

### Utilisation de base

Pour analyser votre codebase avec PHPStan, vous devez utiliser la commande `analyze` et cibler les répertoires appropriés. Par exemple, si vos classes se trouvent dans les répertoires `src` et `tests`, vous pouvez exécuter PHPStan de cette manière :

```
phpstan analyse src tests
```

ou

```
phpstan analyze src tests
```

PHPStan va probablement trouver quelques erreurs, mais ne vous inquiétez pas, votre code est peut-être correct. Les erreurs courantes lors de la première exécution sont généralement :

- Des arguments supplémentaires passés aux fonctions (par exemple, une fonction nécessite deux arguments, mais le code en passe trois).

- Des arguments supplémentaires dans les fonctions print/sprintf (par exemple, la chaîne de format contient un seul emplacement, mais le code passe deux valeurs à remplacer).

- Des erreurs évidentes dans du code mort (inutilisé).

- Des symboles inconnus, comme une « classe introuvable ».

Par défaut, PHPStan n'exécute que les vérifications les plus basiques. 

Les Rule Levels permettent d'activer des analyses plus strictes.

### Option --level

Si votre code n’est pas encore conforme aux typages stricts de PHPStan, pas de panique ! PHPStan propose 11 niveaux de vérification (de 0 à 10) pour adapter l’analyse :

- Niveau 0 → Vérifications basiques (idéal pour commencer)
- Niveau 10 → Analyse la plus stricte (typage précis, règles avancées)

Voici comment utiliser cette commande:

```
phpstan analyse -l 1 src/
```

ou

```
phpstan analyse --level=1 src/
```

Lien vers la documentation complète: [https://phpstan.org/user-guide/getting-started](https://phpstan.org/user-guide/getting-started)


## Psalm

### Introduction


### Installation 
La dernière version exige une version de php >= PHP 8.2 
```
php composer.phar require --dev vimeo/psalm
```

Après l'installation de psalm, il faut générer le fichier de configuration avec la commande suivante:

```
./vendor/bin/psalm --init
```

Psalm analysera votre projet et déterminera un niveau d'erreur approprié pour votre code base.

Ensuite, exécutez Psalm avec la commande suivante :

```
./vendor/bin/psalm --no-cache
```

### Configuration

Par défaut, Psalm utilise un fichier de configuration psalm.xml pour analyser votre codebase. Voici un exemple minimal et comment l’améliorer pour une analyse optimisée :

```
<?xml version="1.0"?>
<psalm
    errorLevel="3"
    xmlns="https://getpsalm.org/schema/config"
>
    <projectFiles>
        <directory name="src" /> <!-- Dossier à analyser -->
    </projectFiles>
</psalm>
```

**Explications :**

- `errorLevel` (1 à 8) : Contrôle la sévérité des erreurs (1 = strict, 8 = permissif).
- `<projectFiles>` : Liste des dossiers/fichers analysés (ex: src/).

Exemple plus avancé:

```
<?xml version="1.0"?>
<psalm
    errorLevel="3"
    resolveFromConfigFile="true"
    xmlns="https://getpsalm.org/schema/config"
>
    <projectFiles>
        <directory name="src" /> <!-- Code principal -->
        <ignoreFiles>
            <directory name="vendor" /> <!-- Exclure les dépendances -->
            <directory name="tests" />  <!-- Exclure les tests (optionnel) -->
        </ignoreFiles>
    </projectFiles>

    <plugins>
        <pluginClass class="Psalm\PhpUnitPlugin\Plugin" /> <!-- Support PHPUnit -->
    </plugins>

    <issueHandlers>
        <MissingReturnType errorLevel="5" /> <!-- Rend certaines vérifications plus flexibles -->
    </issueHandlers>
</psalm>
```

Plus des détails sur le site officiel : [https://psalm.dev/docs/running_psalm/configuration/](https://psalm.dev/docs/running_psalm/configuration/)

## Audit de sécurité avec composer

Certains outils de tests statiques permettent d'auditer les packages installer pour trouver des vulnérabilités en termes de sécurités en consultant les bases des données des vulnérabilités connues. Ici nous allons considérer utiliser composer qui intègre un outils:

Nous allons installer volontairement une version du package avec les vulnérabilités connues, en installant aussi toutes ses dépendances :

```
composer require guzzlehttp/guzzle:6.5.4 --with-all-dependencies -W
```

Après l'installation, nous lançons la commande d'audit ci-dessous :

```
composer audit
```

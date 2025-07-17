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

![error_temps_cout](https://github.com/user-attachments/assets/85d2d1a5-de94-4827-83b4-fb59c17565ea)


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

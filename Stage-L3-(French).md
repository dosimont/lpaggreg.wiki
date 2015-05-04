#Installation, configuration et prise en main de l'environnement de travail

- [ ] Commencer par configurer son adresse mail (voir Annie)
- [ ] Se créer un compte sur la forge Inria (avec son adresse Inria): https://gforge.inria.fr/
- [ ] Paramétrer l'accès en ssh: http://www.linux-france.org/prj/edu/archinet/systeme/ch13s03.html
- [ ] Se créer un compte sur Grid'5000 (éventuellement utile pour les expériences: https://www.grid5000.fr/mediawiki/index.php/Grid5000:Home
- [ ] Choisir comme référé Pierre Ne***n
- [ ] Paramétrer l'accès en ssh
- [ ] Créer un compte github: https://github.com/
- [ ] Télécharger une version d'Eclipse pour le développement C++ (nécessaire pour travailler sur la bibliothèque d'agrégation): http://eclipse.org/downloads/packages/eclipse-ide-cc-developers/lunar
- [ ] Télécharger une version d'Eclipse pour le développement Java (nécessaire pour utiliser l'outil de visualisation Ocelotl): https://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/lunasr2
- [ ] Cloner les dépôts git suivants:
       - [ ] https://github.com/dosimont/lpaggreg
       Il s'agit de la bibliothèque employée pour effectuer l'agrégation.
       - [ ] https://github.com/dosimont/lpaggregjni
       Il s'agit de l'interface JNI qui permet d'appeler du code C++ à partir d'un programme Java.
       - [ ] https://github.com/soctrace-inria/framesoc
       Il s'agit d'une infrastructure de gestion et d'analyse de traces qui contient un certain nombre de fonctionnalités pour stocker et travailler avec les traces. Elle contient également des outils d'analyse tels que des statistiques ou un diagramme de Gantt.
       - [ ] https://github.com/soctrace-inria/framesoc.importers
       Il s'agit d'un pack d'importateurs qui permet de lire et d'importer différents formats de trace dans Framesoc.
       - [ ] https://github.com/soctrace-inria/ocelotl
       Il s'agit d'un outil de visualisation qui fournit une vue d'ensemble de la trace grâce à une méthode d'agrégation (dont l'algorithme est implémenté dans LPAggreg)
       - [ ] https://github.com/dosimont/ozomatli
       Il s'agit d'un outil permettant de lire un modèle microscopique exprimé sous forme textuelle et retournant sous la forme d'un second fichier les différentes agrégations de ce modèle. Utile pour tester LPAgrgeg avec des modèles relativement simples (ne fonctionne qu'avec l'algorithme d'agrégation temporelle).
       - [ ] https://github.com/dosimont/tototl
       Il s'agit d'un outil permettant de benchmarker LPAggreg (nécessite de compiler LPAggreg avec make bench) afin d'évaluer le temps nécessaire à chacune des opérations). Sera utile pour comparer la version actuelle avec la version parallélisée.
       - [ ] https://github.com/dosimont/csvreader
       Il s'agit d'une bibliothèque permettant la lecture de fichiers .csv à partir d'un programme C++. Dépendance nécessaire pour tototl et ozomatli.
- [ ] Configurer l'environnement de développement Framesoc dans Eclipse (Java): 
       https://github.com/soctrace-inria/framesoc/wiki/Framesoc-development-environment-setup
- [ ] Importer également le projet Ocelotl: 
       https://github.com/soctrace-inria/ocelotl/wiki/User-Guide
- [ ] Configurer l'environnement de développement LPAggreg dans Eclipse (C++) en important les projets contenus dans les dépôts lpaggreg, lpaggregjni, ozomatli et tototl, csvreader.

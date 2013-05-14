# c2is-onetea

## Objectifs
L'objectif de C2iS-OneTea est de mettre en place un kick-off, un kick starter, un boilerplate, un bootstrap, etc., enfin peu importe le nom, l'objectif est d'avoir une structure simple, rapide à déployer.

Une page html (php, avec ses includes pour le header et le footer), des dossiers less & css (avec quelques fichiers less de base), un dossier js (avec un fichier d'éxé) et un dossier image.

<br>
## Pré-requis (environnement de travail)
Pour démarrer un projet :
* `node.js/npm` doit être installé : [nodejs.org](http://nodejs.org/)

### (0a) Si GruntJS a déjà été installé, il faut le supprimer :
`npm uninstall -g grunt` <br>

### (0b) Si vous utilisez oneTea pour la première fois, il faut installer grunt-cli et bower en global
$ `npm install -g grunt-cli` <br>
$ `npm install -g bower` <br>

### (1) Installer oneTea dans un dossier projet :
`git clone git://github.com/c2is/c2is-onetea.git` (clone de oneTea)<br>
`cp -rf ./c2is-onetea/* ./` (copie des fichiers de oneTea) <br>
`rm -rf ./c2is-onetea/` (suppression de oneTea) <br>
Pensez à créer le fichier `.bowerrc` avec votre destination (/components, /vendors, ...)
````json
{
  "directory" : "/vendors"
}
````
et votre fichier `.gitignore` s'il n'existe pas déjà <br>

### (2) Pour initialiser un projet :
* Préparation des outils : 
 * lister les plugins Grunt (uglify, less, ...) dans `package.json` et dans `Gruntfile.js` 
 * lister les composants/vendors (jQuery, Modernizr, ...) dans `bower.json` 

* Installation des outils :
 * `npm install` <br>
 * `bower install` <br>
 * `grunt` <br>



<br><br>* * * * * A mettre à jour pour oneTea en version mobile * * * * *<br><br>
## Initier un projet Front-End (Mobile)
* Lancer la commande `onetea -b mobile install` pour rappatrier C2iS-OneTea (branche mobile) dans le répertoire de travail
* Lister les composants souhaités dans le fichier `component.json` | cf [Installation des composants Bower](https://github.com/c2is/c2is-onetea/wiki/Liste-des-composants)
* Lancer la commande `Bower Install` pour éxécuter le `component.json` et les installer dans `/components/`

<br>
## Liste de composants
Vous trouverez une liste des composants que nous utilisons souvent : [Voir la liste des composants 'utiles'](https://github.com/c2is/c2is-onetea/wiki/Liste-des-composants)

N'hésitez pas à la mettre à jour régulièrement.<br><br><br>

### Contact
LGU
<br><br>
# c2is-onetea
=====

## Objectifs
L'objectif de C2iS-OneTea est de mettre en place un kick-off, un kick starter, un boilerplate, un bootstrap, etc., enfin peu importe le nom, l'objectif est d'avoir une structure simple, rapide à déployer.

Une page html (php, avec ses includes pour le header et le footer), un dossier css (avec quelques fichiers less de base), un dossier js (avec un fichier d'éxé) et un dossier image.

<br>
## Pré-requis (environnement de travail)
Pour démarrer un projet :
* `nodeJS` doit être installé (avec les packages `Bower`, `Lessc`, et `UglifyJS`)
* `onetea-shell-utility` doit être installé

### Instalation de NodeJS
nodeJS va nous servir à 2 choses :
* Utiliser `npm` pour télécharger des packages 
* Exécuter ces packages sur le serveur nodeJS
<br>
Télécharger et installer `node.js/npm` [nodejs.org](http://nodejs.org/)

### Installation de packages
* Ouvrir la console (re-fermer si déjà ouverte)
* Lancer les commandes suivantes : <br>
 - Pour Bower: `npm install bower -g` <br>
 - Pour Less: `npm install less -g` <br>
 - Pour UglifyJS: `npm install uglify-js -g` <br>

### Installation de onetea-shell-utility
* Avoir installé [onetea-shell-utility](https://github.com/c2is/onetea-shell-utility)

<br>
## Initier un projet Front-End
* Lancer la commande `onetea install` pour rappatrier C2iS-OneTea dans le répertoire de travail
* Renommer le fichier `example.component.json` en `component.json` : y lister les composants souhaités | cf [Installation des composants Bower](https://github.com/c2is/c2is-onetea/wiki/Liste-des-composants)
* Lancer la commande `Bower Install` pour éxécuter le `component.json` et les installer dans `/components/`
<br>
## Initier un projet Front-End (Mobile)
* Lancer la commande `onetea -b mobile install` pour rappatrier C2iS-OneTea (branch mobile) dans le répertoire de travail
* Renommer le fichier `example.component.json` en `component.json` : y lister les composants souhaités | cf [Installation des composants Bower](https://github.com/c2is/c2is-onetea/wiki/Liste-des-composants)
* Lancer la commande `Bower Install` pour éxécuter le `component.json` et les installer dans `/components/`

<br>
## Compiler/minifier *.less et *.js
Avec OneTea est livré un fichier `compile.cmd` qui permet de lancer les commandes :
* `lessc` : pour compiler les css
* `uglifyjs` : pour compiler les js

Le fichier `compile.cmd` doit être modifié pour personnaliser la liste des fichiers less et js à compiler.
<br>
Dans la console, il suffit de lancer la commande `compile.cmd` pour que lessc et uglifyJS fassent leur boulot.


<br>
## Le projet est initié ? Au boulot !<br>
On ne va pas inventer la poudre, donc pour rappel : 
* On appelle la CSS générée dans `inc_header.php`
```html
<link rel="stylesheet" href="../css/screen.css">
```
* On appelle le(s) JS généré(s) dans `inc_footer.php`
```html
<script src="../js/all.min.js"></script>
<script src="../js/front.js"></script>
```

et après... on intègre ;-) !

<br>
## Liste de composants
Vous trouverez une liste des composants que nous utilisons souvent : [Voir la liste des composants 'utiles'](https://github.com/c2is/c2is-onetea/wiki/Liste-des-composants)

N'hésitez pas à la mettre à jour régulièrement.<br><br><br>

### Contact
LGU
<br><br>
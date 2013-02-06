# c2is-onetea
=====

## Objectifs
L'objectif de C2iS-OneTea est de mettre en place un kick-off, un kick starter, un boilerplate, un bootstrap, etc., enfin peu importe le nom, l'objectif est d'avoir une structure simple, rapide à déployer.

Une page html (php, avec ses includes pour le header et le footer), un dossier css (avec quelques fichiers less de base), un dossier js (avec un fichier d'éxé) et un dossier image.


## Pré-requis (environnement de travail)
Pour démarrer un projet, il faut : 
* Avoir installé `NodeJs` avec les packages : `Bower`, `Lessc` et `UglifyJs` | cf [wiki de C2iS](https://github.com/c2is/wiki/wiki/NodeJS-et-ses-packages-sur-Windows-7)
* Avoir installé [onetea-shell-utility](https://github.com/c2is/onetea-shell-utility)

## Initier un projet Front-End
* Lancer la commande `onetea install` pour rappatrier C2iS-OneTea dans le répertoire de travail
* Renommer le fichier `example.component.json` en `component.json` : y lister les composants souhaités | cf [Installation des composants Bower](https://github.com/c2is/c2is-onetea/wiki/Bower-et-ses-composants)
* Lancer la commande `Bower Install` pour éxécuter le `component.json` et les installer dans `/components/`

## Usages
Une fois le projet initié : au boulot !<br>
Concrètement :<br>
Les composants installés par `Bower` sont installés dans le projet et doivent être appelés dans le DOM:<br>
* `inc_header` pour les css et headJS/Modernizr par exemple<br>
* `inc_footer` pour les JS (avec ou sans head.ready)

## Exemple
Exemple d'intégration d'une feuille de style dans `inc_header.php`
```php
<php /* commande LESS : lessc css/screen.less css/screen.css -x */ ?>
<link rel="stylesheet" href="../css/screen.css">
```
<br>
Exemple d'intégration de javascript dans `inc_footer.php`
```php
<php /*
1/ Combine/minify jquery UI core + mods in `js/jqui.min.js`:
uglifyjs components/jquery-ui/ui/jquery.ui.core.js components/jquery-ui/ui/jquery.ui.menu.js components/jquery-ui/ui/jquery.ui.mouse.js -o js/jqui.min.js 

2/ Combine/minify jquery UI + others components in `js/all.min.js`:
uglifyjs components/jquery/jquery.js components/jquery.colorbox/jquery.colorbox.js js/jqui.min.js -o js/all.min.js 
*/ php
<script src="../js/all.min.js"></script>
<script src="../js/front.js"></script>
```

## _Best Practice_ : minifier, combiner, versionner et cacher les CSS et les JS <br>
* Utilisation des appels standards Drupal : `AddCSS` / `AddJS` ;
* Utilisation d'[UglifyJS](https://github.com/mishoo/UglifyJS2)

## Liste de composants
Vous trouverez une liste des composants que nous utilisons souvent : [Voir la liste des composants 'utiles'](https://github.com/c2is/c2is-onetea/wiki/Liste-des-composants)

N'hésitez pas à la mettre à jour régulièrement.<br><br><br>

### Contact
LGU
<br><br>
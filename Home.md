# c2is-onetea
=====

## Objectifs
L'objectif de C2iS-OneTea est de mettre en place un kick-off, un kick starter, un boilerplate, un bootstrap, etc., enfin peu importe le nom, l'objectif est d'avoir une structure simple, rapide à déployer.

Une page html (php, avec ses includes pour le header et le footer), un dossier css (avec quelques fichiers less de base), un dossier js (avec un fichier d'éxé) et un dossier image.


## Mise en place
Pour démarrer un projet, il faut : <br>
    - Avoir installé `NodeJs` puis `Bower` : doc dispo sur le [wiki de C2iS](https://github.com/c2is/wiki/wiki/Installation-de--Bower-sur-Windows-7)<br>
    - Possibilité d'installer également `Lessc` (ou compiler GUI)<br>
    - Initier son projet avec C2iS-OneTea (`OneTea install`) | cf. https://github.com/c2is/onetea-shell-utility<br>
    - Modifier `component.json` : [Installation des composants Bower](https://github.com/c2is/c2is-onetea/wiki/Installation-des-composants-Bower)<br>
    - Lancer la commande `Bower Install` pour éxécuter le `component.json`

## Usages
Les composants installés par `Bower` sont installés dans le projet et doivent être appelés dans le DOM:<br>
    - `inc_header` pour les css et headJS par exemple<br>
    - `inc_footer` pour les JS (avec ou sans head.ready)

_Best Practice_ : minifier, combiner, versionner et cacher les CSS et les JS <br>
    - Utilisation des appels standards Drupal : `AddCSS` / `AddJS` ;<br>
    - Utilisation d'un script comme `CSS-JS-Booster` (https://github.com/Schepp/CSS-JS-Booster)


## Liste de composants
Vous trouverez une liste des composants que nous utilisons souvent : [Voir la liste des composants 'utiles'](https://github.com/c2is/c2is-onetea/wiki/Liste-des-composants)

N'hésitez pas à la mettre à jour régulièrement.
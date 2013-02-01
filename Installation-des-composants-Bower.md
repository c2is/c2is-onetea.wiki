# Installation des composants Bower

L'installation des composants de OneTea se fait avec [Twitter Bower](http://github.com/twitter/bower).

Dans Bower, les dépendances sont listées dans un fichier ‘component.json’.


```json
{
	"name": "c2is-onetea",
	"version": "1.0",
	"main": "./path/to/main.css",
	"dependencies": {
		"c2is-less": "git@github.com:c2is/c2is-less-component.git",
        "jquery": "~1.8.3",
        "modernizr": "https://raw.github.com/josh/sprockets-modernizr/2.6.2/modernizr.js"
	}
}
```

Les dépendances sont alors installées localement via la commande `bower install`. D'abord les dépendances cherchent à résoudre les possibles conflits, puis sont téléchargées et dézippées dans un sous-dossier local appelé /components. Exemple avec Modernizr :

    /component.json
    /components/modernizr/index.js
    /components/modernizr/modernizr.js

L'approche la plus simple pour utiliser un 'package' Bower est juste de faire une référence au 'package' manuellement depuis une balise script :

```html
<script src="components/modernizr/modernizr.js"></script>
```

Voilà.
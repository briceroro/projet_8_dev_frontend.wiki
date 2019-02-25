# Audit de Performance du site todolistme.net

La partie performance est analysé avec l’outil Google PageSpeed car cette partie sur la console du navigateur est trop dépendante du matériel sur le quel est installé le navigateur.

L’analyse est complété par l’outil Coverage de la console de Chrome.

## Score général sur l'outil Google PageSpeed

**Sur ordinateur**

![](https://github.com/briceroro/projet_8_dev_frontend/blob/master/photo%20wiki/audit1.png)

**Sur mobile**

![](https://github.com/briceroro/projet_8_dev_frontend/blob/master/photo%20wiki/audit2.png)

Nous pouvons déjà voir  que sur mobile le site est nettement moins performant ce qui est problématique tant la part de trafic est important aujourd’hui.

## Résultats en détails

**sur ordinateur**

![](https://github.com/briceroro/projet_8_dev_frontend/blob/master/photo%20wiki/audit3.png)

L’ensemble des critères de réactivité sont au vert, mais le contenu de total de la page n’est visible qu’en 2,2 secondes et interactif avec l’utilisateur en 2,6 secondes ce qui est un score moyen.

**Sur mobile**

![](https://github.com/briceroro/projet_8_dev_frontend/blob/master/photo%20wiki/audit4.png)

Sur Seul un un critère est vert le reste est orange et carrément rouge sur la latence 210 ms et 9,5 seconde pour rendre le site complètement actif.

## Opportunités ( mobile et ordinateur compris) :

![](https://github.com/briceroro/projet_8_dev_frontend/blob/master/photo%20wiki/audit5.png)

L’outil à trouver plusieurs Opportunités d’amélioration :
* En modifiant le format des images nous pouvons gagner 0,76 sec.
* En différent certaines ressources nous pouvons gagner 0,63 seconde ( définir les essentiels).
* En minifiant certain fichier JavaScript nous pouvons gagner 0,3 sec.

## Diagnostic

![](https://github.com/briceroro/projet_8_dev_frontend/blob/master/photo%20wiki/audit6.png)

* Faire en sorte de rendre le texte visible lors du chargement de la police.
* Essentiellement  réduire le temps consacré à l'analyse, la compilation et l'exécution de JavaScript
* Mieux gérer le cache du site afin d’améliorer la vitesse de chargement
* Réduire  l'analyse, la compilation et l'exécution de JS ex :
![](https://github.com/briceroro/projet_8_dev_frontend/blob/master/photo%20wiki/audit7.png)

* Réduire et Optimiser le chargement des ressources longue :
     * font architecsdaughter et abel :  2000 ms
     * show_ads_impl.js (pagead2.googlesyndication.com) - 710 ms
     * javascript_e.js (todolistme.net) - 460 ms
     * lib.js (todolistme.net) - 390 ms
     * lists.js (todolistme.net) - 390 ms
     * widgets.js (twitter) - 350 ms
     * all.js (connect.facebook.net) - 440 ms
     * jquery-2.2.4.min.js (code.jquery) - 350 ms
     * jquery-ui.js (code.jquery.com) - 370 ms
     * /css/style_g.css (todolistme.net) - 250 ms
* Revoir lordre de chargment des ressources a fin de fluidifier le chargement de la page

## Analyse complémentaire avec Coverage

![](https://github.com/briceroro/projet_8_dev_frontend/blob/master/photo%20wiki/audit9.png)

Nous pouvons voir qu’en plus des ressources que nous coûte Jquery nous ne l’utilisons qu’a  35 % .


## Conclusion:

**Fonction utile a récupérer :**

* Le site todolistme.net permet de synchroniser ses todos sur un compte alors que notre site ne permet que d’enregistrer ses todos sur la mémoire du navigateur.
* Possibilité de travailler hors connexion.
* Possibilité de priorisé ses todos entre aujourd’hui et plus tard.
* Possibilité d’utiliser des listes pour classifié ses todos.
* Le  site utilise un partage sur les réseaux sociaux, voir également comment pouvoir effectuer un partage moins gourmand en temps de chargement de la page.

**Amélioration à apporter en cas de  « scaling » :**

* Utiliser si possible une police intégré ( gain de vitesse et surtout besoin d’une police lisible pour du todo)
* Mieux gérer l’ordre et le chargement des ressources .
* Éviter au maximum l’utilisation de script externe .
* Réduire au maximum la taille des ressources à chargés ( minifier, zip...)

# Le projet est divisé en 3 partie:

## la partie node modules:
Afin d'installer les modules il faut utiliser NPM.

* Installation du framework Jasmine pour les tests
* Installation des fichiers complémentaires todomvc pour gérer certaines fonctions du site.
* des fichiers de licence et package.JSON

## les tests unitaires:

dossier tests composé:

* specRunner.html (pour vérifier les résultats des tests)
* controllerSpec.js (pour écrire les tests)

## Le code:

il est composé :

* du fichier html 
* d’un dossier Js qui regroupe les fonctions du site (décrit ci-dessous).


### app.js:

**todo():**  sert à configurer un nouveau de todo.
* @param {string}Nom du todo.

**setView() :** ajoute la fonction setView à notre nouvelle liste ( voir view.js)


### controller.js:

**controller() :** sert à controller la view et le model.
* @param {object} view.
* @param {object} model.

**controller.prototype.setview () :** sert initialiser la view.
 * @param {string} '' | 'active' | ‘completed'.

**controller.prototype.showactive () :** sert à afficher les todos actifs.

**controller.prototype.showCompleted() :** sert à afficher les todos terminés.

**controller.prototype.addItem():** sert à ajouter un todo.
* @param {string} contenu du todo.

**controller.prototype.editItem() :** sert à modifier un todo.
* @param {number} ID de l’élément.

**controller.prototype.editItemSave() :** sert à enregistrer la modification d’un todo modifié.
* @param {number} ID de l’élément.
* @param {string} contenu de l’élément.

**controller.prototype.editItemCancel() :** sert à annuler la modification d’un item.
* @param {number} ID de l’élément.

**controller.prototype.removeItem() :** sert à supprimer un todo.
* @param {number} ID de l’élément.

**controller.prototype.removeCompletedItem() :** sert à supprimer
 les todos terminés.

**controller.prototype.toggleComplete() :** sert à cocher ou décocher un todo.
* @param {number} ID de l’élément.
* @param {object} La case à cocher pour vérifier l’état.
* @param {boolean|undefined}  sert à empêcher le re-filtrage des éléments.

**controller.prototype.toggleAll() :** sert à cocher ou décocher la totalité des todos.
* @param  {boolean} true/false.

**controller.prototype._updatecount() :** sert à mettre a jour le nombre de todos.

**controller.prototype._filter():** sert à filtrer les todos ( All, actif, completed).
* @param {boolean|undefined} force à repeindre des objets.

**controller.prototype._updatefilterState():** sert à mettre à jour les états du filtre de navigation.
* @param {string} '' | 'active' | ‘completed'.




### helpers.js:

**window.qs ():** sert à récupérer des élément avec le sélecteur CSS querySelector. ( qs = querySelector)

**window.qsa ():** sert à récupérer des élément avec le sélecteur CSS querySelectorAll. ( qsa = querySelectorAll)

**window.$delegate():** sert à attacher un gestionnaire d’événement au élément correspondant.
* @param {object} cible.
* @param {function} vérifie que l’event est compatible avec l’élément.
* @param  {boolean} true/false.
* @param  {function} callback.

**window.$parent():** sert à rechercher le parent d’un élément. @param {object} élément sélectionné.
* @param {object} tagName.



### model.js:

**model():** sert à créer un nouveau model de todo.
* @param {object} fait référence à la DB coté navigateur.

**model.prototype.create():** sert à créer un nouveau model de todo.
* @param {string} contenu du todo.
* @param  {function} callback.

**model.prototype.read():** sert à récupérer un/des model(s) de
todo(s)existant .
* @param {string|number|object}[requête] Une requête pour faire correspondre les modèles.
* @param  {function} callback.

**model.prototype.update():** sert à mettre à jour un model de todo existant.
*  @param {number} ID du model à modifier.
*  @param {object} Les propriétés à mettre à jour et leur nouvelle valeur.
*  @param  {function} callback.

**model.prototype.remove():** sert à supprimer un model de todo existant.
* @param {number} ID du model à supprimer.
* @param  {function} callback.

**model.prototype.removeAll ():** sert à supprimer la totalité des modèles de todos.
* @param  {function} callback.

**model.prototype.getCount ():** sert à compter le nombre de modèles de todos.

* renvoie le nombre total de todos.


### strore.js:

**Store() :** sert à créer une pseudo DB dans le navigateur.
* @param {string} nom de la DB .
* @param  {function} callback.

**Store.prototype.find() :** sert à chercher un élément particulier dans la DB en fonction des paramètre choisis.
* @param {object} requête à comparer exemple: 
* db.find({foo: 'bar', hello: 'world'}, function (data) {
	 *	 // data will return any items that have foo: bar and
	 *	 // hello: world in their properties
	 * })
* @param  {function} callback.

**Store.prototype.findAll() :** sert à retrouver la totalité des élément de la DB.
* @param  {function} callback.

**Store.prototype.save() :** sert à enregistre les données dans la DB lors de la création ou modification.
* @param {object}données à enregistrer dans la DB.
* @param {function} callback.
* @param {number} facultatif pour entrer un ID d’un élément a modifié.

**Store.prototype.remove() :** sert à supprimer un item de la DB a partir de son ID.
* @param  {number} ID du todo.
* @param {function} callback.

**Store.prototype.drop():** sert à effacer la DB et repartir sur une nouvelle vide.
* @param {function} callback.

### template.js:

**template() :** Sert à définir le template par défaut

**template.prototype.show() :** sert à insérer dans le template les information d’un todo.
* @param  {object} (data).
* @returns {string} Chaine HTML d’un élément <li> .

**template.prototype.itemCounter() :** Sert à gérer l’affichage du nombre de todos.
* @param {number}Nombre de todos actifs.
* @returns {string} Chaine contenant le nombre de todos.

**template.prototype.clearCompletedButton() :** Sert à effacer les todos terminés.
* @param  {[type]} Nombre de todos complétés.
* @returns {string} Chaine contenant le nombre de todos.


### view.js:

**View.prototype.removeItem() :** sert à supprimer un todo .
* @param  {number} ID du todo.

**View.prototype_clearCompletedButton() :** sert à vider la liste des todos complètes.
* @param  {number} nombre d’éléments cochés.
* @param  {boolean} true/false.

View.prototype._setFilter() sert définir la page visible.
* @param  {string} 3 type de valeur  possible (‘’ , active , completed)

                                      
**View.prototype._elementComplete() :** sert à completer ou dé-compléter un element.
* @param  {number} ID du todo.
* @param  {boolean} true/false.

**View.prototype._editItem() :** sert à définir le contenu d’un élément a modifer.
* @param  {number} ID du todo.
* @param  {string} contenu de la modification.


**View.prototype._editItemDone() :** sert à remplacer le contenu de défini par editItem() d’un élément.
* @param  {number} ID du todo.
* @param  {string} contenu de la modification.


**View.prototype.render() :** sert afficher dans le dom les éléments.
* @param  {string} fonction utilisé.
* @param  {object}paramètre utilisé.

**View.prototype._itemId() :** sert à ajouter un ID a un élément.
* @param  {object}élément sélectionné.

**View.prototype._bindItemEditDone() :** sert à redéfinir la vue lorsque l’édition d’un élément se termine par une validation.
* @param  {function} callback.

**View.prototype._bindItemEditCancel() :** sert à redéfinir la vue lorsque l’édition d’un élément se termine par une annulation.
* @param  {function} callback.

**View.prototype.bind() :** sert à assurer la liaison avec les fonctions de controllers.js.
* @param  {function} événement en actif.
* @param  {function} callback.
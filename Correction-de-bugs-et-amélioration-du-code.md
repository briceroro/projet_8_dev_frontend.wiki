## Corrections des bugs

**bug 1 :** ligne 95 dans controller.js ( addd au lieu de add)

**bug2 :** ligne 19 label relié à aucun id dans le html ( rajout id dans le input )

**bug secondaire :** fichier HTML Jasmine sans  "meta charset="utf-8" ( provoquait une erreur d'affichage sur Firefox)

## modifications du code :

1)

Template.prototype.show = function (data) {
    
		var i, l;
		var view = '';

		for (i = 0, l = data.length; i < l; i++) {
			var template = this.defaultTemplate;
			var completed = '';
			var checked = '';

			if (data[i].completed) {
				completed = 'completed';
				checked = 'checked';
			}

			template = template.replace('{{id}}', data[i].id);
			template = template.replace('{{title}}', escape(data[i].title));
			template = template.replace('{{completed}}', completed);
			template = template.replace('{{checked}}', checked);

			view = view + template;
		}

		return view;
	};

**remplacé par :**

Suppression des variables inutiles.

	Template.prototype.show = function (data) {
		
		let view = '';

		for (let i = 0; i < data.length; i++) {
			let template = this.defaultTemplate;
			let completed = '';
			let checked = '';

			if (data[i].completed) {
				completed = 'completed';
				checked = 'checked';
			}

			template = template.replace('{{id}}', data[i].id);
			template = template.replace('{{title}}', escape(data[i].title));
			template = template.replace('{{completed}}', completed);
			template = template.replace('{{checked}}', checked);

			 view = view + template;
		}

		return view;
	};

2)

        Template.prototype.clearCompletedButton = function (completedTodos) {

		if (completedTodos > 0) {
			return 'Clear completed';
		} else {
			return '';
		}
	};

**remplacé par :**

Else est inutile dans ce cas.


        Template.prototype.clearCompletedButton = function (completedTodos) {
		if (completedTodos > 0) {
			return 'Clear completed';
		}
	};

3)

	Controller.prototype.removeItem = function (id) {
		var self = this;
		var items;
		self.model.read(function(data) {
			items = data;
		});

		items.forEach(function(item) {
            
			if (item.id === id) {
				console.log("Element with ID: " + id + " has been removed.");
			}
		});

		self.model.remove(id, function () {
			self.view.render('removeItem', id);
		});

		self._filter();
	};


remplacé par :

Suppression de la boucle qui affiche des informations dans la console.

	Controller.prototype.removeItem = function (id) {
		var self = this;
		var items;
		self.model.read(function(data) {
			items = data;
		});

		self.model.remove(id, function () {
			self.view.render('removeItem', id);
		});

		self._filter();
	};
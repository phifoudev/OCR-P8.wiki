L'application est basée sur le modèle Model View Controller.

* Le modèle (Model) contient les données à afficher. ex: SQL
* La vue (View) contient la présentation de l'interface graphique. ex: HTML & CSS
* Le contrôleur (Controller) contient la logique concernant les actions effectuées par l'utilisateur. ex: JavaScript

# Javascript
## app.js

Permet d'instancier l'application avec la classe `Todo`.

## controller.js

Modifie le modèle et la vue suivant les actions réalisées par l'utilisateur avec la classe `Controller`.

`setView()`: Charge et initialise la vue.

`showAll()`: Décoché au chargement. Récupère les tâches et les affiche dans la liste.

`showActive()`: Fournit toutes les tâches actives.

`showCompleted()`: Fournit toutes les tâches complètes.

`addItem()`: A utiliser chaque fois qu'on veut ajouter une tâche. A insérer dans l'objet voulu, changera le DOM et sauvegarde la nouvelle tâche.

`editItem()`: Déclenche l'édition d'une tâche.

`editItemSave()`: Valide la fin de l'édition de la tâche.

`editItemCancel()`: Annule l'édition de la tâche.

`removeItem()`: Permet de supprimer la tâche du DOM et de storage par son ID.

`removeCompletedItems()`: Supprime toutes les tâches finies du DOM et de storage.

`toggleComplete()`: Donne l'ID du modèle et une checkbox, puis met à jour la tâche dans l'espace de stockage en fonction de l'état de la checkbox.

`toggleAll()`: Bascule toutes les checkboxs en état on / off. A passer dans l'objet voulu.
	
`_updateCount()`:Met à jour les endroits de la page qui changent en fonction du nombre de tâches restantes.

`_filter()`: Refiltre la liste des tâches.

`_updateFilterState()`: Met à jour l'état du filtre sélectionné.
	
## helpers.js

Aide pour la manipulation du DOM.

`window.qs`: Récupère les éléments CSS par leurs sélecteurs. `qs` = Query Selector.

`window.qsa`: Récupère tout les éléments CSS par leurs sélecteurs. `qsa` = Query Selector All.

`window.$on`: eventListener.

`window.$delegate`: Tout les elements ..........

`window.$parent`: Trouver l'élément parent d'un tag.
		
	
## model.js
Permet de créer un nouvel objet `Model` et permettre le stockage des informations dans `LocalStorage`.

`create()`: Crée un nouvel modèle.

`read()`: Trouve et retourne un modéle dans l'espace de stockage. Ne retourne rien si aucune requête est spécifiée.

`update()`: met à jour une tâche.

`remove()`: enlever une tâches du stockage.

`removeAll()`: enlever tout les tâches du stockage.

`getCount()`: retourne le nombre de tâches.


## store.js
Permet de créer une BDD temporaire dans `LocalStorage`.

`find()`: Trouve les tâches a partir d'une requête.

`findAll()`: Retourne toute les tâches de l'espace de stockage.

`save()`: Sauvegarde une tâche dans la BDD.

`remove()`: Supprime une tâche de la BDD suivant son ID.

`drop()`: Vide la BDD actuelle et crée une nouvelle BDD.
	
	
	
## template.js
Permet de créer le modèle par défaut.

`show()`: Crée les balises `<li>` de chaque tâches.

`itemCounter()`: Compteur de tâches restantes.
	
`clearCompletedButton()`: Affiche 'Clear completed' lors du vidage de la liste.
	
	
## view.js
Permet la manipulation du DOM et fait la liaison entre le model et le controller.

`_removeItem`: Supprime une tâche.

`_clearCompletedButton`: Affiche ou non 'Clear completed'.

`_setFilter()`:

`elementComplete()`:

`_editItem()`:

`_editItemDone()`

`showEntries`

`removeItem`

`updateElementCount`

`clearCompletedButton`

`contentBlockVisibility`

`toggleAll`

`setFilter`

`clearNewTodo`

`elementComplete`

`editItem`

`editItemDone`

`_itemId()`

`_bindItemEditDone()`

`_bindItemEditCancel()`

`bind()`




# CSS
## index.css

Feuille de style de l'application.


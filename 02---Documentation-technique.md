L'application est basée sur le modèle Model View Controller (MVC).

* Le modèle (Model) contient les données à afficher. ex: SQL
* La vue (View) contient la présentation de l'interface graphique. ex: HTML & CSS
* Le contrôleur (Controller) contient la logique concernant les actions effectuées par l'utilisateur. ex: JavaScript

# Javascript
## app.js

Permet d'instancier l'application avec la classe `Todo`. 
On y instancie dans les arguments de son constructeur les classes nécessaires à son fonctionnement.

`setView()`: Permet de changer la vue en fonction de l'adresse actuelle.

## helpers.js

Aide pour la manipulation du DOM. Se substitue à l'utilisation d'une librairie.

`window.qs`: Récupère les éléments html par leurs sélecteurs CSS. `qs` = Query Selector.

`window.qsa`: Récupère tout les éléments html par leurs sélecteurs CSS. `qsa` = Query Selector All.

`window.$on`: Lie un élément voulu à addEventListener.

`window.$delegate`: Lie un gestionnaire d'évenement pour tout les éléments correspondant au sélecteur actuel ou futur, basé sur un élément racine.

`window.$parent`: Trouver l'élément parent d'un élement html a partir d'un tag.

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

## model.js
Permet de créer un nouvel objet `Model` et permettre la manipulation des informations dans `LocalStorage`.

`create()`: Crée un nouvel modèle.

`read()`: Trouve et retourne un modéle dans l'espace de stockage. Ne retourne rien si aucune requête est spécifiée.

`update()`: met à jour une tâche.

`remove()`: enlever une tâches du stockage.

`removeAll()`: enlever tout les tâches du stockage.

`getCount()`: retourne le nombre de tâches.


## store.js
Permet de créer une BDD temporaire avec la classe `Store` dans `LocalStorage`.

`find()`: Trouve les tâches a partir d'une requête.

`findAll()`: Retourne toute les tâches de l'espace de stockage.

`save()`: Sauvegarde une tâche dans la BDD.

`remove()`: Supprime une tâche de la BDD suivant son ID.

`drop()`: Vide la BDD actuelle et crée une nouvelle BDD.
	
	
	
## template.js
Permet de créer le modèle par défaut avec la classe `Template`.

`show()`: Crée les balises `<li>` de chaque tâches.

`itemCounter()`: Compteur de tâches restantes.
	
`clearCompletedButton()`: Affiche 'Clear completed' si les tâches complétées sont supérieur à 0.
	
	
## view.js
Permet la manipulation du DOM et fait la liaison entre le model et le controller. On utilise dans les méthodes les selecteurs créer dans `helpers.js`.

`_removeItem`: Supprime une tâche.

`_clearCompletedButton`: Affiche ou non 'Clear completed'.

`_setFilter()`: Filtre les résultats suivant la page sélectionnée.

`elementComplete()`: Définit si une tâche est complète ou non.

`_editItem()`: Affichage lors de l'édition d'une tâche.

`_editItemDone()`: Affichage lors de la fin de l'édition d'une tâche.

`render()`: Permet de gérer l'affichage avec les fonctions suivantes:

* `showEntries`: Affiche les tâches.

* `removeItem`: Supprime une tâche.

* `updateElementCount`: Met à jour le nombre de tâches.

* `clearCompletedButton`: Met à jour l'affichage de 'Clear completed'.

* `contentBlockVisibility`: Affiche ou non le footer.

* `toggleAll`: Bascule toutes les tâches.

* `setFilter`: Affiche le filtre voulu.

* `clearNewTodo`: Réinitialise le champ de saisie principal.

* `elementComplete`: Affiche une tâche complète.

* `editItem`: Choisit une tâche en cours d'édition.

* `editItemDone`: Ferme une tâche en cours d'édition.

`_itemId()`: Retourne l'ID d'une tâche.

`_bindItemEditDone()`: Gère l'arrêt d'édition d'une tâche.

`_bindItemEditCancel()`: Gère l'annulation d'édition d'une tâche.

`bind()`: Gère le JavaScript suivant l'événement retourné.

# CSS
## index.css

Feuille de style de l'application.


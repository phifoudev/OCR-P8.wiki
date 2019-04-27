## Global

Passage du code en ES6:
* Création de classes avec constructeur au lieu de fonctions et prototypes.
* Ajout de fonctions fléchées.
* Modification des chaînes de caractères multi-lignes.
* Amélioration des modèles de libellés.

## Javascript

### controller.js
[#93](https://github.com/phifoudev/OCR-P8/blob/72dc0272aa5f5d6f4abfc1734acd40937d5c4ead/js/controller.js#L93): Faute de frappe avec 3 d au lieu de 2 d à la méthode `addItem()` qui empêchait l'ajout d'un item.

### store.js

[#84](https://github.com/phifoudev/OCR-P8/blob/72dc0272aa5f5d6f4abfc1734acd40937d5c4ead/js/store.js#L84): Changement de la génération d'un ID unique avec la méthode `Date.now()`.

[#117](https://github.com/phifoudev/OCR-P8/blob/72dc0272aa5f5d6f4abfc1734acd40937d5c4ead/js/store.js#L117): Suppression d'une boucle inutile dans la méthode `remove()` qui vérifiait si un ID était égale à un ID.

### template.js
[#61](https://github.com/phifoudev/OCR-P8/blob/24b256d7c405a608f580f000aeaf183eae9017da/js/template.js#L61): Méthode show(). Suppression des variables i et l et ajout de let dans la boucle. Remplacement de `view = view + template` par `view += template`.

## CSS

### index.css
[#189-195](https://github.com/phifoudev/OCR-P8/blob/72dc0272aa5f5d6f4abfc1734acd40937d5c4ead/node_modules/todomvc-app-css/index.css#L189): changement pour permettre l'affichage des checkbox. Utilisation de la pseudo-classe `:checked` et changement de `content:` par `background-image:`.

## Tests Jasmine

Les tests unitaires ajoutés sont accessibles dans le fichier [`ControllerSpec.js`](https://github.com/phifoudev/OCR-P8/blob/master/test/ControllerSpec.js) aux lignes suivantes: 
* [#61](https://github.com/phifoudev/OCR-P8/blob/dfec6e5e33967b671f7e0efbdbb71998a96bf2d2/test/ControllerSpec.js#L61): Afficher les entrées au démarrage.
* [#91](https://github.com/phifoudev/OCR-P8/blob/dfec6e5e33967b671f7e0efbdbb71998a96bf2d2/test/ControllerSpec.js#L91): Voir les entrées actives.
* [#103](https://github.com/phifoudev/OCR-P8/blob/dfec6e5e33967b671f7e0efbdbb71998a96bf2d2/test/ControllerSpec.js#L103): Lire les entrées actives.
* [#115](https://github.com/phifoudev/OCR-P8/blob/dfec6e5e33967b671f7e0efbdbb71998a96bf2d2/test/ControllerSpec.js#L115): Voir les entrées complétées.
* [#127](https://github.com/phifoudev/OCR-P8/blob/dfec6e5e33967b671f7e0efbdbb71998a96bf2d2/test/ControllerSpec.js#L127): Lire les entrées complétées.
* [#158](https://github.com/phifoudev/OCR-P8/blob/dfec6e5e33967b671f7e0efbdbb71998a96bf2d2/test/ControllerSpec.js#L158): Mettre en surbrillance le filtre "All" par défaut.
* [#169](https://github.com/phifoudev/OCR-P8/blob/dfec6e5e33967b671f7e0efbdbb71998a96bf2d2/test/ControllerSpec.js#L169): Mettre en surbrillance le filtre "Active" au basculement sur la vue active.
* [#182](https://github.com/phifoudev/OCR-P8/blob/dfec6e5e33967b671f7e0efbdbb71998a96bf2d2/test/ControllerSpec.js#L182): Basculer toutes les tâches en 'terminées'.
* [#195](https://github.com/phifoudev/OCR-P8/blob/dfec6e5e33967b671f7e0efbdbb71998a96bf2d2/test/ControllerSpec.js#L195): Mettre à jour la vue.
* [#210](https://github.com/phifoudev/OCR-P8/blob/dfec6e5e33967b671f7e0efbdbb71998a96bf2d2/test/ControllerSpec.js#L210): Ajouter une nouvelle tâche au modèle.
* [#257](https://github.com/phifoudev/OCR-P8/blob/dfec6e5e33967b671f7e0efbdbb71998a96bf2d2/test/ControllerSpec.js#L257): Supprimer une entrée du modèle.
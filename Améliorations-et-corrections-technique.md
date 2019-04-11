# Améliorations et corrections technique

## Global

Passage du code en ES6:
* Création de classes avec constructeur au lieu de fonctions et prototypes.
* Ajout de fonctions fléchées.
* Modification des chaînes de caractères multi-lignes.
* Amélioration des modèles de libellés.

## Bugs

### controller.js
[#93](https://github.com/phifoudev/OCR-P8/blob/72dc0272aa5f5d6f4abfc1734acd40937d5c4ead/js/controller.js#L93): Faute de frappe avec 3 d au lieu de 2 d à la méthode addItem() qui empêchait l'ajout d'un item.

### index.css
#189-#195: changement pour permettre l'affichage des checkbox. Utilisation de la pseudo-classe :checkbox et changement de content: par background-image:.
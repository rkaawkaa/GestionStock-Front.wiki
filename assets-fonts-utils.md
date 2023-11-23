## Les dossiers assets, fonts et utils

1. Le dossier **assets** définit un objet contenant des constantes utilisées dans l'application. Les constantes définies dans cet objet peuvent être importées dans d'autres fichiers JavaScript pour être utilisées dans l'ensemble de l'application.

Cet objet contient des constantes telles que :

- Le titre de l'application (title).
- Les différents états possibles d'un matériel (material_state).
- Les attributs d'un matériel (material_attributes), comme le nom et l'état.
- Les différentes possibilités d'état pour un matériel (material_state_possibilities), comme neuf, bon, abimé ou obsolète.
- Les différents textes utilisés dans l'interface utilisateur pour les boutons et les libellés (borrow, return, cancel, confirm, etc.).

En utilisant des constantes plutôt que des chaînes de caractères en dur, cela permet de centraliser la gestion du texte utilisé dans l'application. De plus, cela facilite la maintenance et la traduction de l'application si celle-ci venait à s'internationaliser, car tous les textes sont stockés dans un seul fichier.
<br>

2. Le dossier **fonts** contient l'import de plusieurs polices utilisées dans l'application. On peut ainsi les utiliser partout dans l'application.

3. Le dossier **utils** contient des fonctions utilitaires, générales et réutilisables comme par exemple la fonction permettant,à partir d'un texte, de mettre la première lettre en majuscule. Cette fonction peut être importer dans tous les fichiers de l'application. Cela permet de ne pas avoir à réecrire plusieurs fois une fonction que l'on utilise à différents endroits en la centralisant. 
<br><br>
**Retour à la page Home en cliquant [ici](home)**
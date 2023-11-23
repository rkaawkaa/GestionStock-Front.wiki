Le dossier **component** contient les composants réutilisables et leurs fichiers de style css respectifs. <br>
Voici la liste exhaustive des composants: 
- MUIBorrower utilisé dans la page d'emprunt pour gérer le nom et le groupe de l'emprunteur
- MUIDatePicker utilisé pour gérer la sélection d'une date.
- MUIInput qui permet de créer un champ de saisie.
- MUISelect qui permet de créer un champ de selections
- Table qui permet de créer une table.
<br>
Ces composants sont faciles à comprendre, à maintenir et à tester, ce qui permet de gagner du temps et de réduire les coûts de développement dans le cas de sprints ultérieurs. De plus, ils sont très faciles à réutiliser et à intégrer dans d'autres parties de l'application, ce qui permet de réduire les redondances et d'améliorer la cohérence globale du code. <br><br>
Par exemple, concernant le composant MUIInput, il contient ces props permettant une bonne réutilisabilité :<br><br>
1. label: une chaîne de caractères représentant le label du champ de saisie.<br>
2. onChange: une fonction de rappel qui est appelée lorsque la valeur du champ de saisie change.<br>
3. error: une chaîne de caractères optionnelle représentant le message d'erreur à afficher.<br>
4. placeholder: une chaîne de caractères optionnelle représentant le texte de l'infobulle à afficher lorsque le champ de saisie est vide.<br>
5. autofocus: un booléen optionnel qui indique si le champ de saisie doit être automatiquement sélectionné lorsqu'il est affiché.<br>
6. value: une chaîne de caractères optionnelle représentant la valeur actuelle du champ de saisie.<br>
7.isNecessary: un booléen optionnel qui indique si le champ de saisie est obligatoire ou non.<br><br>
Ces props permettent de personnaliser l'apparence et le comportement du champ de saisie en fonction des besoins de l'application, et de déclencher des actions spécifiques lorsque l'utilisateur interagit avec le champ de saisie.
<br><br>

**Retour à la page Home en cliquant [ici](home)**
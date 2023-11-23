# Architecture du projet

Le projet est décomposé en plusieurs dossiers : 
- api
- assets
- fonts
- components
- models
- pages
- utils

A la racine se trouve simplement les fichiers de setup, ainsi que les fichiers App.tsx, Index.tsx et leurs fichiers css respectifs. 

Dans le fichier App.tsx, nous indiquons simplement les différents routes et indiquons que celle par défaut est "Home": 
![image](https://github.com/rkaawkaa/GestionStock-Front/assets/88223901/57a2a5e6-08b8-402c-8beb-ca4a00138a30)


Le dossier **api** est le lieu où est répertoriée toutes les fonctions faisant des appels API GET. <br>
Le dossier **assets** contient des données comme du texte et des couleurs que nous utilisons à différents endroits de l'application.<br>
Le dossier **fonts** contient simplement l'import de plusieurs polices.<br>
Le dossier **models** contient des interface TypeScript (une sorte de contrat qui définit les propriétés et les types des valeurs associées à un objet.) C'est un dossier où l'on définit la structure que doit prendre certains objets. (comme les matériels empruntés par exemple.)<br>
Le dossier **components** contient les composants réutilisables React ainsi que leurs fichiers css. (comme par exemple un daypicker.)<br>
Le dossier **page** contient les composants React qui sont des pages entières et qui sont accessibles par des routes. (par exemple la page d'emprunt.)<br>
Finalement, le dossier **utils** définit des fonctions usuelles, générales et réutilisables à différents endroits de l'application.

**Retour à la page Home en cliquant [ici](home)**
Nous allons montrer ici quelques captures d'écran de l'application Web KIOSQUE IUT à travers un scénario utilisateur simple. Nous allons imaginer que nous faisons partie du secrétariat, que nous devons emprunter un matériel en bon état avec de légères rayures à un étudiant, puis 15 jours plus tard, nous devons gérer le retour de ce matériel, indiquant qu'il a été rendu abimé, avec de plus grosses rayures sur l'écran, et que nous devons parler à Stephane pour voir s'il faut l'envoyer en réparation. 


1. Notre étudiant souhaite emprunt un MacBook. Nous nous connectons à l'application Web et consultons la liste des matériels disponibles pour voir si nous pouvons trouver ce qu'il cherche : <br>
![image](https://github.com/rkaawkaa/GestionStock-Front/assets/88223901/5127cb73-53b0-4e49-addf-aecb68f0f9f1)<br><br>
2. Nous voyons que le macbook 12 convient. Nous cliquons sur le bouton d'emprunt et arrivons sur cette page : <br>
![image](https://github.com/rkaawkaa/GestionStock-Front/assets/88223901/328e8ef8-3a34-46cd-98eb-41e53226094b)<br>
![image](https://github.com/rkaawkaa/GestionStock-Front/assets/88223901/425bc06d-4624-4939-9922-90925483ada7)<br>
Cette page nous redonne les informations sur le matériel et nous permets de les modifier. Nous devons aussi indiquer les informations concernant l'emprunt.<br>
3. Nous demandons les informations d'emprunt à l'étudiant ( son nom, son prénom, la date de retour d'emprunt souhaitée etc...) et nous les renseignons : <br>
![image](uploads/a1720c45d8f451f34e520fa9d0eebddf/image.png)<br>
Celui-ci s'appelle DUPONT Jean. Il est connu de notre base de donnée et est en DUT 1ère année. Il souhaite emprunter le macbook seulement pour le weekend et le rendre lundi 13 mars. <br>
4. Nous confirmons l'emprunt en cliquant sur Confirmer. La requète est traitée et nous arrivons à nouveau sur la page d'accueil, avec nos tableaux qui ont bien été mis à jour :<br>
![image](uploads/905e01794a9bdf3a7b19cc9b1403254f/image.png)<br>
![image](uploads/adf09375d9fcfc2c4e99921e9c3d5f78/image.png)<br>
5. Nous sommes lundi 13 mars et DUPONT Jean nous ramène le matériel en mauvais état. Nous cliquons sur le bouton Retour pour ce matériel. Nous arrivons sur la page de retour d'emprunt: <br>
![image](uploads/284789a416f6fd494f4dac74925aa26f/image.png)<br>
Nous avons les informations concernant l'emprunt ainsi que la possibilité de modifier l'état du matériel.<br>
![image](uploads/01e9ef1545e60d791a47e15b6bb6da90/image.png)<br>
6. Nous modifions l'état du matériel et renseignons la date de rendu du matériel :<br>
![image](uploads/98957c8ddcca117d5f72948aaa26896c/image.png)<br>
7. Nous confirmons le retour d'emprunt avec la modification des données. Un toast nous indique que la requète a bien été traité, et nous retournons sur la page d'accueil, avec les tableaux mis à jour. Nous pouvons voir notre matériel désormais dans le tableau des matériels en attente : <br>
![image](uploads/8d9c02c2db3ea347b53ff165f79850cc/image.png)<br>
![image](uploads/e737cd7bb6e7c7500b34b370522213f5/image.png)<br>
Ceux-ci sont triés selon la date de rendu. <br><br><br>
**Retour à la page Home en cliquant [ici](home)**
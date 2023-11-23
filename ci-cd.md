Les dossiers **ci et k8s** contiennent le code pour l'intégration et le déploiement continu avec kubernetes. <br>
Le fichier Dockerfile est un fichier de configuration qui permet de créer une image Docker de l'application front-end React. Ce fichier contient des instructions pour construire l'image Docker, en installant les dépendances de l'application, en compilant l'application et en copiant les fichiers dans une image Nginx pour le déploiement.

Le fichier de configuration "default.conf" est utilisé par Nginx pour définir les paramètres de serveur web. Il indique que Nginx doit écouter sur le port 80 et qu'il doit servir les fichiers de l'application à partir du répertoire /var/www/html.

<br>
Le fichier deployment.yaml définit la configuration de déploiement pour l'application front-end React. Il crée un seul pod avec une image Docker Nginx et définit un secret d'authentification pour la récupération de l'image.

  

Le fichier ingress.yaml définit les règles de routage pour l'application front-end React. Il crée une entrée dans le service de réseau pour diriger les demandes entrantes vers l'application. Il utilise également une classe d'ingress Nginx pour gérer les demandes HTTP.
   
  

Le fichier service.yaml crée un service Kubernetes qui expose l'application front-end React en interne. Il crée un port pour diriger les demandes HTTP vers l'application et définit le sélecteur d'étiquettes pour le pod de l'application.  
   

**Retour à la page Home en cliquant [ici](home)**
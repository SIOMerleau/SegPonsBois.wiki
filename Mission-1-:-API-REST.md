# Création d'une API REST
[Cours Laravel Sillo](https://laravel.sillo.org/posts/cours-laravel-12-les-donnees-les-ressources-dapi)

# Tests avec Postman
## obtenir le code source de la requête 
Cliquer sur l'icône </>, en haut à droite de la fenêtre de Postman<br>
<img width="286" height="35" alt="image" src="https://github.com/user-attachments/assets/42b216b5-4361-4446-98d8-a0dbf976d942" />
<br>
Un nouveau panneau latéral droit apparaît, appelé "Code snippet", avec une liste déroulante de protocoles/langages<br>
<img width="337" height="243" alt="image" src="https://github.com/user-attachments/assets/0bdf1d1a-db35-4704-b97c-787b927ce2de" /><br>
Vous pouvez choisir votre type de rendu dans la liste et cliquer sur l'icône "Copier".<br>
Exemple ci-dessous après copier-coller : <br>
curl --location 'http://127.0.0.1:5000/' \
--header 'Content-Type: application/x-www-form-urlencoded'


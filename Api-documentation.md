# Introduction

Dans ce wiki j'explique comment lancé votre api en local (cette méthode est général je ne tiens pas compte de vos alias ).

# Coté symfony

Rien de bien méchant il vous suffit de faire un php bin/console server:run

# Coté angular

1. Faire un npm start au lieu de ng serve --open
Mais pourquoi ??
Pour comprendre il faut allé dans le package.json et regardé le contenu de la section "script" -> start
2. Vous pourrez maintenant accéder à l'api via http://localhost:4200/administration/api

exemple : http://localhost:4200/administration/api/user -> retourne tous les utilisateur sous format json

Oui j'ai rajouté /api !

/!\ Important cette méthode n'est valable que en recette et en local. Il faut mettre en place une autre solution le jour ou nous passons l'application en prod


--- Wiki incomplet (manque la doc pour accèder au back office une fois loggé en adminstrateur ---
 
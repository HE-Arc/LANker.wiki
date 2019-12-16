## État actuel
Les fonctionnalités suivantes ont été implémenté :
* Utilisateur
	* CRUD
		* inscription
		* affichage du profil utilisateur
		* modification des informations de l'utilisateur
		* suppression du compte
	* Profil
		* informations générales (nom, email, ...)
		* description de profil
		* jeux préférés (récupéré de IGDB)
		* statistiques de l'utilisateur
	*	recherche d'utilisateur
* Événement
	* CRUD
		* création d'événement
		* affichage de l'événement
		* modification des informations de l'événement
		* suppression d'un événement
	* événement privé (accessible depuis profil) ou publique
	* jeux dans l'événement (récupéré de IGDB)
	* Invitation par mail à un événement
	* recherche d'événement
* Page d'administration

## Améliorations possibles
 * Événement
	 * invitation via le site (notifications)
	 * recherche avancée
		 * catégorie, jeux, etc...
	 * relancer un événement expiré
	 * tri des événements par proximité (avec de la localisation)
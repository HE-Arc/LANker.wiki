## Déploiement local
Cloner la dernière version du site (master) dans le dossier www du serveur web local.

Ne pas oublier d'installer les dépendances (voir ci-dessous).

## Déploiement serveur
Télécharger le projet zippé depuis la branche de déploiement (deploy) et le dé-zipper dans le fichier www du serveur web.

Ne pas oublier d'installer les dépendances (voir ci-dessous).

## Généralités
### Initialisation
Pour commencer, lancer les commandes `composer update` et `composer install`

Ensuite, créer la base de donnée et lancer les migrations avec `php artisan migrate`
### Voyager
Installation : `php artisan voyager:install --with-dummy`

Création d'un administrateur: `php artisan voyager:admin your@email.com --create`

### Images du site
Dé-zipper l'archive contenant les images dans le dossier  `storage/app/public`.

Archive des images : [lanker_images.zip](https://github.com/HE-Arc/LANker/wiki/img/lanker_images.zip)

### API IGDB
génération du fichier de configration (`config/igdb.php`): 

`php artisan vendor:publish --provider="MarcReichel\IGDBLaravel\IGDBLaravelServiceProvider"`

Dans le fichier, changer `api_token` à `env('IGDB_TOKEN', '625d5912c042a63ff683f937bea915f4')`
### Configuration du serveur de mail
La configuration du serveur de mail se fait dans le fichier `.env`.

Pour plus d'infos voir (par exemple): [How to send an Email in Laravel using Gmail SMTP Server](https://medium.com/@agavitalis/how-to-send-an-email-in-laravel-using-gmail-smtp-server-53d962f01a0c)
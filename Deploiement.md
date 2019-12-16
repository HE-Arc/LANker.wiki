## Généralités
### Voyager
Installation : `php artisan voyager:install --with-dummy`

Création d'un administrateur: `php artisan voyager:admin your@email.com --create`
### API IGDB
génération du fichier de configration (config/igdb.php): 

`php artisan vendor:publish --provider="MarcReichel\IGDBLaravel\IGDBLaravelServiceProvider"`

Dans le fichier, changer "api_tocken" à "625d5912c042a63ff683f937bea915f4"

## Déploiement local

## Déploiement serveur
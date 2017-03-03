Welcome to the TDD_team_meetings wiki!
# Installation 
 Clone [this](https://github.com/B00065939/TDD_team_meetings) repository

### Command
 * `composer instal`  
During installation you be asked to provide parameters to create `"app/config/parameters.yml"` file  

## PhpStorm plugins
* [Symfony2 PhpStorm Plugin](http://symfony2-plugin.espend.de/)  
Then go to `Settings>Languages & Frameworks>PHP>Symfony` to `Enable Plugin for this Project`
* [PHP Annotations](https://plugins.jetbrains.com/plugin/7320-php-annotations)

## Database commands 
* To create the DB- `php ./bin/console doctrine:database:create` 
* To create the DB migration file `php ./bin/console doctrine:migrations:migrate` 
* To migrate DB `php ./bin/console doctrine:migrations:migrate`
* To load e testing date into the DB `php ./bin/console doctrine:fixtures:load`

## Start server
* `php bin\console server:run`
* [localhost:8000](localhost:8000)
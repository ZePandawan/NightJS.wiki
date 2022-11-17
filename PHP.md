# Partie PHP

## Prérequis
Si vous décidez d'héberger votre propre version web, n'oublier pas de dézipper le fichier "Api-Discord.rar" dans le dossier "rendu1_Php" <br>

## Accès à la page web
Afin d'accéder à l'interface utilisateur, vous devrer rentrer cette adresse dans votre navigateur : <br>
http://bot.nightjs.ovh/ <br><br>

Voici la page d'accueil du site ! Pour le moment les pages web ne sont pas reliées entre elles, nous allons effectuer cette opération lors du prochain sprint ! <br>
Voici comment accéder au contenu des autres pages : <br>
### Page "Commands"
http://bot.nightjs.ovh/commands.php <br>

### Page "Info Commands"
http://bot.nightjs.ovh/info_commands.php <br>

### Page "Dashboard"
http://bot.nightjs.ovh/dashboard.php <br>


## Utilitaire des tests unitaires : **PHPUnit** 
### Installation
[Site Officiel PHPUnit](https://phpunit.readthedocs.io/fr/latest/installation.html) <br><br>

1 - Télécharger l'archive PHP (PHAR)  <br>
2 - Créer un répertoire pour les binaires PHP; ex. : C:\bin <br>
3 - Ajouter ;C:bin à votre variable d’environnement PATH <br>
4 - Télécharger [https://phar.phpunit.de/phpunit-|version|.phar](https://phar.phpunit.de/phpunit-%7Cversion%7C.phar) et sauvegarder le fichier sous C:\bin\phpunit.phar <br>
5 - Ouvrir une ligne de commande et créer un script batch (dans C:\bin\phpunit.cmd): <br>
    `C:\Users\username>  cd C:\bin` <br>
    `C:\bin>  echo @php "%~dp0phpunit.phar" %* > phpunit.cmd`<br>
    `C:\bin>  exit` <br>
6 - Ouvrez une nouvelle ligne de commande et confirmez que vous pouvez exécuter PHPUnit à partir de n’importe quel chemin: <br>
    `C:\Users\username>  phpunit --version`<br>

### Utilisation
Les tests unitaires vérifient le bon respect de la relation d'entrée/sortie implémentée par notre spécification. De plus, ils statuent l'échec ou la réussite d'une vérification effectuée.

## Utilitaire des tests d'acceptations : **PHP**
### Installation
[Site Guide d'installation PHP](https://www.sitepoint.com/how-to-install-php-on-windows/) <br><br>

1 - Télécharger les fichiers PHP [ici](https://www.php.net/downloads.php) <br>
2 - Extraire les fichiers dans un fichier "php" situé sur la racine de votre C:\ <br>
3 - Configurer le fichier php.ini <br>
4 - Ajouter C:\php à votre variable d’environnement PATH <br>
5 - Configurer PHP comme étant une module Apache <br><br>

### Utilisation
Les tests d'acceptations vérifient la conformité entre la réalisation du projet (ou partie du projet) et la demande du client.


## Utilitaire doublures et simulacres lors des tests unitaires : **PHPUnit**
### Utilisation
Les doublures et simulacres simulent des comportements du projet afin de vérifier et contrôler la bonne exécution du programme. Ces derniers testent notre code même lorsque nous avons des objets inaccessibles.


## Calculateur de couverture de code : **PHPUnit**
### Utilisation
PHPUnit peut générer un rapport de couverture de code HTML aussi bien que des fichiers de log en XML avec les informations de couverture de code dans différents formats. Les informations de couverture de code peuvent aussi être rapportées en text et exportées en PHP pour un traitement ultérieur.


## Calculateur de score ABC : ****
### Installation

### Utilisation

## Calculateur de complexité cyclomatique : **PHPMetrics**
### Installation
[Site d'aide à l'installation](https://phpmetrics.github.io/website/getting-started/)<br><br>

Prérequis : Posséder [Composer](https://getcomposer.org/) <br>
1 - `composer global require 'phpmetrics/phpmetrics''`

### Utilisation
PHPMetrics effectue une analyse statique du code et récupère des informations telles que : maintenabilité; complexité; cohésion. <br>
Le logiciel se focalise sur des critères de qualité d'un code source : indice de maintenabilité, effort de compréhension ou encore difficulté de lecture du code… Il fournit un très grand nombre d'indicateurs.

## Extracteur de diagrammes de classes ou équivalent : ****
### Utilisation
Il n'existe pas de diagramme de classes en PHP. Un diagramme des cas d'utilisation et un scénario des différentes interactions du site web seront créés. 
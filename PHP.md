# Partie PHP
## Utilitaire des tests unitaires : **PHPUnit** 
### Installation
[Site Officiel PHPUnit](https://phpunit.readthedocs.io/fr/latest/installation.html) <br><br>
1 - Télécharger l'archive PHP (PHAR)  <br>
2 - Créer un répertoire pour les binaires PHP; ex. : C:\bin <br>
3 - Ajouter ;C:bin à votre variable d’environnement PATH <br>
4 - Télécharger [https://phar.phpunit.de/phpunit-|version|.phar](https://phar.phpunit.de/phpunit-%7Cversion%7C.phar) et sauvegarder le fichier sous C:\bin\phpunit.phar <br>
5 - Ouvrir une ligne de commande (par exemple, appuyez WindowsR » et tapez cmd » ENTER) <br>
6 - Créer un script batch (dans C:\bin\phpunit.cmd): <br>
    `C:\Users\username>  cd C:\bin` <br>
    `C:\bin>  echo @php "%~dp0phpunit.phar" %* > phpunit.cmd`<br>
    `C:\bin>  exit` <br>
7 - Ouvrez une nouvelle ligne de commande et confirmez que vous pouvez exécuter PHPUnit à partir de n’importe quel chemin: <br>
    `C:\Users\username>  phpunit --version`<br>

### Utilisation
Les tests unitaires vérifient le bon respect de la relation d'entrée/sortie implémentée par notre spécification. De plus, ils statuent l'échec ou la réussite d'une vérification effectuée.
## Utilitaire des tests d'acceptations : **PHP**
### Installation

### Utilisation

## Utilitaire doublures et simulacres lors des tests unitaires : **PHPUnit**
### Utilisation

## Calculateur de couverture de code : **PHPUnit**
### Utilisation

## Calculateur de score ABC : ****
### Installation

### Utilisation

## Calculateur de complexité cyclomatique : **PHPMetrics**
### Installation

### Utilisation

## Extracteur de diagrammes de classes ou équivalent : ****
### Installation

### Utilisation

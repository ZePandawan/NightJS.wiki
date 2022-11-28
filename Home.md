# Sommaire :
[1. Description du projet](https://github.com/ZePandawan/NightJS/wiki#1-description-du-projet-) <br>
[2. Partie JavaScript](https://github.com/ZePandawan/NightJS/wiki/JavaScript) <br>
[3. Partie PHP](https://github.com/ZePandawan/NightJS/wiki/PHP) <br>

# 1. Description du projet : 
## 1.1. But du projet : 
Le projet NightJS correspond à un bot Discord qui aura plusieurs commandes disponibles. Il sera développé en JavaScript avec NodeJS et notamment l'api Discord qui est indispensable ici. La particularité de ce bot sera sa connexion avec un site web qui lui sera hébergé en HTML, PHP, JavaScript également. Depuis ce site web, nous allons pouvoir faire des modifications sur l'administration du bot selon les serveurs sur lesquels il est mais également faire des changements globaux.

## 1.2. Différents cas d'utilisation : 

Premier cas : Si vous souhaitez simplement inviter le bot sur votre serveur Discord il vous suffira de cliquer sur ce lien et de suivre les étapes données par Discord : https://discord.com/api/oauth2/authorize?client_id=1017543400020516906&permissions=8&scope=bot

Deuxième cas : Vous souhaitez créer votre propre bot ? Il faudra alors suivre tout ce qui est expliqué dans le 1.3.

## 1.3. Exigences NightJS Bot : 
Pour héberger ce bot sur votre ordinateur il va vous falloir certaines informations et applications. Premièrement, pour posséder son propre Bot Discord vous allez devoir créer une application (nom donné par Discord) sur le site https://discord.com/developers afin de récupérer un "token" de connexion au bot. Il vous faudra également récuperer votre "application id". La dernière chose à récupérer sera l'ID du serveur que vous voudrez utiliser comme serveur de test. Ensuite, après avoir téléchargé le code source du bot il va falloir créer un document `config.json` dans le dossier `Config`. Ce fichier devra contenir ces lignes de code : 
```json
{
    "clientId":"YOUR_APPLICATION_ID",
    "guildId":"YOUR_GUILD_ID",
    "token":"YOUR_TOKEN"
}
```
Une fois ce fichier crée et remplis, vous devrez installer `NodeJS` qui permettra d'exécuter le bot sur votre machine. Pour se faire, rendez-vous sur le [site officiel de NodeJS](https://nodejs.org/en/download/) puis télécharger et installer la version qui correspond à votre machine.<br>
La dernière étape sera d'ouvrir un `Powershell` si vous êtes sur Windows ou un `Terminal` sur Linux, de vous déplacer à la racine du répertoire (dossier `NightJS` puis effectuer un `npm init` puis un `npm install discord.js` (cette étape est facultative car avec le code source présent ici l'API de Discord devrait déjà être installée). Il ne vous restera plus qu'à effectuer la commande `node Code/` depuis la racine du projet pour pouvoir lancer votre Bot !



***
# Table of contents :
 
[1. Project Description](https://github.com/ZePandawan/NightJS/wiki#1-description-du-projet-) <br>
[2. JavaScript Part](https://github.com/ZePandawan/NightJS/wiki/JavaScript) <br>
[3. PHP Part](https://github.com/ZePandawan/NightJS/wiki/PHP) <br>

# 1. Project Description: 
## 1.1. Project goal: 
The NightJS project corresponds to a Discord bot that will have several commands available. It will be developed in JavaScript with NodeJS and in particular the Discord api which is essential here. The particularity of this bot will be its connection with a website which will be hosted in HTML, PHP, JavaScript also. From this website, we will be able to make modifications on the administration of the bot according to the servers on which it is but also to make global changes.

## 1.2 Requirements NightJS Bot : 
To host this bot on your computer you will need some information and applications. First of all, to own your own Discord Bot you will have to create an application (name given by Discord) on the website https://discord.com/developers to get a "token" to connect to the bot. You will also have to get your application id. The last thing to get is the ID of the server you want to use as a test server. Then, after having downloaded the source code of the bot you will have to create a `config.json` document in the `Config` folder. This file should contain these lines of code: 
```json
{
    "clientId":"YOUR_APPLICATION_ID",
    "guildId":"YOUR_GUILD_ID",
    "token":"YOUR_TOKEN"
}
```
Once this file is created and filled, you will have to install `NodeJS` which will allow to run the bot on your machine. To do this, go to the [official NodeJS website](https://nodejs.org/en/download/) then download and install the version that corresponds to your machine.
The last step will be to open a `Powershell` if you are on Windows or a `Terminal` on Linux, to move to the root of the directory (NightJS folder) and then perform a `npm init` and then a `npm install discord.js` (this step is optional because with the source code present here the Discord API should already be installed). All you have to do now is run the `node Code/` command from the root of the project to launch your Bot!

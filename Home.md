

![](https://github.com/meriemchebaane/CallTime/blob/master/call%20time.png)


## Groupe:

* Nom 1 : Ibrahim Abdelkader, IAM
* Nom 2 :  Meriem Chebaane, IAM

## C’est quoi « Call Time » ? : 

Avez-vous déjà été déborder par le nombre d’appels et de messages entrants ?

Avez-vous déjà été déranger par un collègue du travail pendant votre soirée de fin de semaine ?   



Notre solution « Call Time » proposera une solution ultime à tout problème de ce genre et aura comme objectif d’aider les personnes possédant une grande liste de contact avec un grand trafic d’appels et de SMS généralement difficile à gérer.
« Call Time » permettra de distinguer entre deux types d’appelants « Autorisé et non Autorisé » dans une plage horaire bien spécifique et suivant des calculs basés sur la listes des appels et SMS téléphoniques.

## Le scénario d’utilisation typique : 

On considère une personne lambda appelé Bob qui a choisit d'installer "Call Time" pour répondre à ses besoins spécifiques.

Le premier besoin de Bob était d'avoir deux listes résumant ses contacts en deux groupe "autorisés et non autorisés" triés par ordre prioritaire et actualisés pour chaque période de la journée.

Le deuxième Besoin de Bob est d'avoir une application qui lui garantie une protection temps réel des appels non désirables pendants les différentes phases de sa longue journée. C'est pourquoi en assistant à sa réunion importante aujourd'hui, Bob n'a rien à craindre des appels aléatoires de son ami Daniel car il sait d'avance que même si ce dernier l'appelle en ce moment "Call Time" va lui rappeler de le recontacter ultérieurement.  
   
## Matériel de travail : 

* 	Référence du Smartphone : Huawei P8 Lite
* 	Caractéristiques de l'OS : Android 6.0
* 	Caractéristiques des environnements logiciels utilisables pour développer sur ce SmartPhone : Android studio
* 	Caractéristiques techniques :
	  * Lien vers les fiches techniques du constructeur : http://consumer.huawei.com/en/phones/p8-lite	       
          * Résumé des fiches techniques en termes de ressources du SmartPhone (capteurs mais aussi Data collectés par le 
            Mobile) : Capteur de lumière, Capteur de proximité, Accéléromètre, NFC, GPS

## Ressources utilisées dans le Projet : 

En termes de capteur, nous utilisant les informations stockées dans le système du SmartPhone afin d’obtenir l’historique liée aux appels.

Pour les appels on se focalisera sur :

* Les appels en absence
* Les appels émis
* Les appels reçus 
* Le nom du contact lié à l’appel 
* La date et l’heure de l’appel

On se basera sur les Api de Android afin d’accéder à la base de données des appels stockés dans la mémoire du téléphone.

## L’algorithme d’apprentissage utilisé : 

On utilisera l’algorithme RANDOM FOREST qui est un algorithme d’apprentissage automatique basé sur la méthode de classification et régression qui opère par la construction d’arbres de décisions dans un premier temps d’apprentissage en se basant sur les concepts de sous-espaces aléatoires et le Bagging puis il génère une classe qui est la mode des autres classes. Les forêts de décision aléatoires corrigent aussi les arbres de décision de se surajouter à leur ensemble d'apprentissage.
Pour notre solution on utilisera alors quatre instances de l’algorithme de RANDOM FOREST représentant les quatre périodes principales de la journée afin de s’adapter aux besoins des utilisateurs.
Ces périodes sont :
* La matinée
* La pause du déjeuner
* L’après midi
* Le soir

L’algorithme définira alors les contacts autorisés et non autorisés pour chacune de ces périodes en se basant sur un ensemble de critères. 

## L'architecture globale de "Call Time" :

  ![](https://github.com/meriemchebaane/CallTime/blob/master/Image2.png)

La communication entre les différentes composantes de notre système sera effectuée à l’aide du protocole REST.
Ce système est composé de trois parties principales:
* Une application cliente qui permet l'accès et la récupération des données téléphoniques (appels, SMS et contacts), l'intégration et l'utilisation de Firebase afin de mettre à jour la base de données en temps réel, l'affichage des contacts désirable et non désirable pour chaque période de la journée et la gestion des notifications (autorisation de l'accès au données téléphonique, rappel d'appeler un contact,etc.)
* Un serveur contenant toute la logique des traitement de données: l'algorithme d’apprentissage à utiliser 
* Une base de données en temps réel grâce à Firebase

## Rendu Final :
Ci-dessous le lien pour accéder au code source final de la partie backend (serveurnode js) et la partie mobile (projet android studio) : https://github.com/meriemchebaane/CallTime/tree/master/Rendu%20Final/D%C3%89VELOPPEMENT

Pour installer l'application mobile sur cible Android, suivre les étapes suivantes: 
- Téléchargement : télécharger l'APK suivant sur votre téléphone mobile : https://github.com/meriemchebaane/CallTime/blob/master/Rendu%20Final/D%C3%89PLOIEMENT/APPs%20SMART%20PHONE/Call-Time.apk

- Choisir “Téléchargement direct”
- Allez dans l'application “Téléchargement” et cliquez sur le fichier .apk
- Sélectionnez “Installer”
- Ouvrir l'application
- Vérifier aussi si tous les autorisations de permissions sont bien délivrées
- Cliquez sur “Le bouton au-dessous” pour synchroniser les données, attention vous devez avoir un accès à internet 3G, 4G ou WIFI. 
- Suite à la synchronisation des données, vous recevez une liste des favoris dans le plage de temps actuel comme ci-dessous:

![](https://github.com/meriemchebaane/CallTime/blob/master/Image1.png)

- De plus il exist en arrière plan un service qui bloc les appels entrants défavorisés dans ce plage de temps.

Vous trouvez plus de détails sur le rendu final (description du code, deploiement et des limites de projet) dans le lien suivant: https://github.com/meriemchebaane/CallTime/tree/master/Rendu%20Final

- Déploiement: https://github.com/meriemchebaane/CallTime/tree/master/Rendu%20Final/D%C3%89PLOIEMENT
- Développement: https://github.com/meriemchebaane/CallTime/tree/master/Rendu%20Final/D%C3%89VELOPPEMENT
- Limites: https://github.com/meriemchebaane/CallTime/blob/master/Rendu%20Final/Limits.docx



 

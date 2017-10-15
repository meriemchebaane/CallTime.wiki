## Groupe:

* Nom 1 : Ibrahim Abdelkader, IAM
* Nom 2 :  Meriem Chebaane, IAM

## C’est quoi « Call Time » ? : 

Avez-vous déjà été déborder par le nombre d’appels et de messages entrants ?

Avez-vous déjà été déranger par un collègue du travail pendant votre soirée ?   

Avez-vous déjà oublié de rappeler votre collègue lequel vous avez ignoré l’appel pendant des heures autres que les heures du travail ?

Notre solution « Call Time » proposera une solution ultime à tout problème de ce genre et aura comme objectif d’aider les personnes possédant une grande liste de contact avec un grand trafic d’appels et de messages généralement difficile à gérer.
« Call Time » permettra de distinguer entre deux types d’appelants « Autorisé et non Autorisé » dans une plage horaire bien spécifique et suivant des calculs basés sur une multitude de paramétré récupérer des actions antérieures de l’utilisateur.

## Le scénario d’utilisation typique : 

On considère une personne lambda appelé Bob, Bob utilise « Call Time » depuis quelques jours, aujourd’hui Bob a sa liste de contacts actualisé par ordre de contact autorisé pour cette période de la journée.
Aussi Bob assiste aujourd’hui une réunion importante avec ses supérieurs et il avait oublié de mettre son téléphone en mode réunion, pendant ce temps Daniel, un ami de Bob, est une personne non souhaitée pendant les heures du travail. Notre application décidera alors de bloquer l’appel de Daniel mais ce n’est pas tout, dès que les heures de travail s’achèvent « Call Time » proposera de réappeler Daniel mais si Bob avait l’habitude d’ignoré les messages et les appels de Daniel « Call Time » afficherait en premier une option pour le bloquer.

## Matériel de travail : 

* 	Référence du Smartphone : Huawei P8 Lite
* 	Caractéristiques de l'OS : Android 6.0
* 	Caractéristiques des environnements logiciels utilisables pour développer sur ce SmartPhone : Android studio, Visual Studio (Xamarin)
* 	Caractéristiques techniques :
	  * Lien vers les fiches techniques du constructeur : http://consumer.huawei.com/en/phones/p8-lite	       
          * Résumé des fiches techniques en termes de ressources du SmartPhone (capteurs mais aussi Data collectés par le 
            Mobile) : Capteur de lumière, Capteur de proximité, Accéléromètre, NFC, GPS

## Ressources utilisées dans le Projet : 

En termes de capteur, nous utilisant les informations stockées dans le système du SmartPhone afin d’obtenir l’historique liée aux appels et messages.

Pour les appels on se focalisera sur :

* Les appels en absence
* Les appels émis
* Les appels reçus 
* Le nom du contact lié à l’appel 
* La date et l’heure de l’appel

Pour les messages on se focalisera sur :
 
* Les messages lus
* Les messages non lus 
* Le nom du contact lié au message
* La date et l’heure de du message

On se basera sur les Api de Android afin d’accéder à la base de données des messages et des appels stockés dans la mémoire du téléphone.

## L’algorithme d’apprentissage utilisé : 

On utilisera l’algorithme RANDOM FOREST qui est un algorithme d’apprentissage automatique basé sur la méthode de classification et régression qui opère par la construction d’arbres de décisions dans un premier temps d’apprentissage en se basant sur les concepts de sous-espaces aléatoires et le Bagging puis il génère une classe qui est la mode des autres classes. Les forêts de décision aléatoires corrigent aussi les arbres de décision de se surajouter à leur ensemble d'apprentissage.
Pour notre solution on utilisera alors quatre instances de l’algorithme de RANDOM FOREST représentant les quatre périodes principales de la journée afin de s’adapter aux besoins des utilisateurs.
Ces périodes sont :
* La matinée
* La pause du déjeuner
* L’après midi
* Le soir
L’algorithme calculera alors les contacts autorisés pour chacune de ces périodes en se basant sur un nombre bien définit de paramètres liés aux entrées.  



 

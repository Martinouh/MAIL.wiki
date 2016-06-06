#Qu'est-ce qu'un serveur mail : 

Un serveur de messagerie électronique est un logiciel serveur de courrier électronique. Il a pour vocation de transférer les messages électroniques d'un serveur à un autre. Un utilisateur n'est jamais en contact direct avec ce serveur mais utilise soit un client de messagerie, soit une messagerie web, qui se charge de contacter le serveur pour envoyer ou recevoir les messages.
La plupart des serveurs de messagerie actuels disposent des fonctions d'envoi et de réception, mais elles sont indépendantes, et peuvent être dissociées physiquement.

#Installation : 

> docker-compose up -d mail

#Configuration : 

Ouvrir dovecot et postfix au réseau 


### Maintenance : 

Ajouter un utilisateur : 

> docker run --rm \

>  -e MAIL_USER=user1@domain.tld \

>  -e MAIL_PASS=mypassword \

>  -ti tvial/docker-mailserver:latest \

>  /bin/sh -c 'echo "$MAIL_USER|$(doveadm pw -s CRAM-MD5 -u $MAIL_USER -p $MAIL_PASS)"' >> config/postfix-accounts.cf

Arrêter le container : 

> docker stop mail

Fonctione avec le --name du container

Supprimer le container arrêté : 

> docker rm mail

Accèder au container en mode console : 

> docker exec -it mail bash 
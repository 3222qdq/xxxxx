Modification a faire : 

=catlock, affiche la liste des catégories catlock

Nouvel commands : 
=autoacc <user>
Ajoute un utilisateur qui sera toujours acc a nos PV

=autoacc
Affiche la liste des utilisateurs qui sont ACC (Uniquement la liste des autoacc de la personne qui a executé la commande)

=wall <user>
Ajoute un utilisateurs sur les commandes : 
=validmoov
=valideco
=validmute
En gros l'utilisateurs qui est =wall, est automatiquement valid pour ces commandes.

=wall 
Affiche la liste des utilisateurs qui sont wall

=pvinfo <ID>
Affiche les informations sur un vocal PV, si ID pas présicé donne les infos sur le PV ou la personne est en vocal 


Renome les commandes (Mettre le reste du code a jour) : 
=validmoov -> =wmv
=validdeco -> =wdc
=validmute -> =wmt

Il faut que les SYS, Owner et WL sois distint a chaque serveur. SI il y'a un membre SYS ajouté sur un serveur ca n'affectera pas les autres serveur. Le/les sys+ ne sont pas affecté.

Il faut que le propriétaire d'un serveur sois automatiquement SYS+.

Il faut que le bot sois fait pour être utilisé sur plusieurs serveur en même temps, fait en sorte que sa sois possible.

Autres

Mets a jour les commandes =help et =helpall avec les nouvel commandes et modifications
Pour les nouvel commandes et modifications, fait comme le reste de code
Mets a jour le code pour un fichier par commands
Mest le bot en stream, avec un statut personnalisable depuis le config.json
Modifie pour que tout les footer du bot, sa sois celui du config.json (Ajoute le)


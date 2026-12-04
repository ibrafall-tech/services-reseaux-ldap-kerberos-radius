# Services réseaux — LDAP, Kerberos, FreeRADIUS

Mise en place d'une infrastructure d'authentification centralisée sous Linux : annuaire LDAP, authentification Kerberos et contrôle d'accès RADIUS, complétés par la messagerie, le partage de fichiers et la ToIP.

## Contexte
Projet de fin de module Services réseaux, Master 1 SRT (ESP/UCAD), 2024-2025.

## Ce qui a été fait
- **Socle** : mise à jour du système, SSH, pare-feu UFW, adresse IP fixe.
- **OpenLDAP** : installation, création de l'organisation, de l'unité d'organisation `users` et d'un utilisateur (fichiers LDIF, mot de passe chiffré).
- **Kerberos** :
  - création du royaume et de la base, compte administrateur, ajout de l'utilisateur ;
  - obtention d'un ticket ;
  - intégration à LDAP : authentification SASL/GSSAPI réussie.
- **FreeRADIUS** : module LDAP activé ; l'utilisateur est authentifié via LDAP/Kerberos (réponse `Access-Accept`).
- **DNS** : enregistrements SRV et NAPTR pour SIP, LDAP et Kerberos.
- **ToIP** : Asterisk compilé et configuré.
- **Messagerie** : serveur iRedMail, filtres Sieve dans Dovecot et Roundcube (réponse automatique).
- **Administration et partage** : SSH par clé (mot de passe désactivé), partage Samba.

## Ce que j'en retiens
Un seul compte, défini dans l'annuaire, sert à toutes les authentifications : Kerberos pour les tickets, RADIUS pour l'accès réseau. C'est le principe d'une gestion centralisée des identités.

## Contenu
- `docs/` : rapport (95 pages, pas à pas avec captures).

## Co-auteurs
Hamit Hamir Mahamat, Mouhamadou Moustapha Ba, Moussa Diallo.

## Licence
Contenu rédactionnel — tous droits réservés.

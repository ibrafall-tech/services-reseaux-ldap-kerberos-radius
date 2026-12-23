# Services réseau : annuaire LDAP, Kerberos et RADIUS

> Installation, **en équipe de quatre**, des services d'une entreprise fictive sous Linux : un annuaire **OpenLDAP**, l'authentification **Kerberos**, un serveur **FreeRADIUS** et le **DNS**, puis la téléphonie, la messagerie, l'accès à distance et le partage de fichiers.

Projet de fin de module **Services réseaux**, Master 1 SRT (ESP/UCAD), 2024-2025.

**Équipe** : Ibrahima Fall, Hamit Hamir Mahamat, Mouhamadou Moustapha Ba et Moussa Diallo.

📄 **[Lire le rapport complet (PDF, 95 pages)](docs/RAPPORT%20SERVICE%20RESEAUX.pdf)** : chaque étape avec sa capture.

---

## En une image

![Réponse Access-Accept de FreeRADIUS](images/04-radius-access-accept.png)

Le serveur RADIUS accepte l'utilisateur `ibra` (`Access-Accept`). Les mots de passe sont masqués, ici comme dans le rapport.

## Objectif

Dans une entreprise, un employé ne devrait pas avoir un compte différent sur chaque équipement. Le projet met en place les briques d'une gestion centralisée :

- **LDAP** : l'annuaire, qui contient les utilisateurs ;
- **Kerberos** : l'authentification par tickets, sans renvoyer le mot de passe à chaque service ;
- **RADIUS** : l'autorisation d'accès au réseau, pour une borne Wi-Fi ou un commutateur.

```mermaid
flowchart TD
    U["Utilisateur"] -->|"demande d'accès"| R["FreeRADIUS"]
    U -->|"demande de ticket"| K["Kerberos<br/>SMARTTECH.SN"]
    R --> L["OpenLDAP<br/>dc=smarttech,dc=sn"]
    R --> K
    K -->|"ticket accepté (GSSAPI)"| L
    D["DNS BIND9<br/>smarttech.sn"] -.->|"indique où sont les services"| U
```

## Les machines

| Machine | Système | Services |
|---|---|---|
| 192.168.1.100 | Ubuntu 24.04 | OpenLDAP, Kerberos, FreeRADIUS, BIND9, Asterisk |
| 192.168.1.185 | Ubuntu 22.04 | Messagerie iRedMail, Prosody |
| 192.168.1.95 | Kali Linux | SSH par clé, partage Samba |

## Ce qui est vérifié

| Service | Preuve dans le rapport |
|---|---|
| **OpenLDAP** | `ldapsearch` retrouve l'utilisateur `ibra` dans l'unité `users` |
| **Kerberos** | `klist` affiche le ticket obtenu par `ibra` |
| **LDAP avec Kerberos** | `ldapwhoami -Y GSSAPI` reconnaît `ibra` grâce à son ticket |
| **FreeRADIUS** | `radtest` reçoit la réponse `Access-Accept` |
| **DNS** | `nslookup` renvoie les enregistrements SRV et NAPTR |
| **Téléphonie** | Appel établi entre deux postes Zoiper |
| **Messagerie** | E-mail envoyé depuis Roundcube et reçu sur une boîte externe |
| **SSH** | Connexion avec une clé, mot de passe désactivé |
| **Samba** | Partage ouvert depuis un poste Windows |

---

## 1. L'annuaire OpenLDAP

Création de l'organisation `smarttech`, de l'unité `users` et d'un utilisateur à partir de fichiers LDIF. Le mot de passe est enregistré sous forme d'empreinte, jamais en clair.

![Recherche de l'utilisateur dans l'annuaire](images/01-ldap-utilisateur.png)

## 2. L'authentification Kerberos

Création du royaume `SMARTTECH.SN`, du compte administrateur et de l'utilisateur. Une fois authentifié, `ibra` reçoit un ticket :

![Ticket Kerberos affiché par klist](images/02-kerberos-ticket.png)

L'annuaire reçoit ensuite sa propre clé Kerberos (fichier *keytab*). Il reconnaît alors l'utilisateur grâce à son ticket :

![Authentification GSSAPI réussie](images/03-ldap-gssapi.png)

## 3. L'accès réseau avec FreeRADIUS

Activation des modules LDAP et Kerberos, puis déclaration des équipements autorisés à interroger le serveur. Le test `radtest` renvoie `Access-Accept` (capture en haut de page).

## 4. Le DNS

Les enregistrements **SRV** indiquent quel serveur et quel port répondent pour SIP, LDAP et Kerberos ; les enregistrements **NAPTR** orientent les clients SIP.

| Fichier de zone `smarttech.sn` | Vérification avec `nslookup` |
|---|---|
| ![Zone DNS](images/05-zone-dns.png) | ![Réponses DNS](images/06-dns-verification.png) |

## 5. Les autres services

**Téléphonie** : Asterisk 20 compilé depuis les sources, trois postes et une file d'attente.

![Appel entre deux postes](images/07-asterisk-appel.png)

**Messagerie** : iRedMail (Postfix, Dovecot, Roundcube), boîtes avec quota, réponse automatique avec Sieve ; SpamAssassin et ClamAV reliés à Postfix par Amavis. Un serveur de discussion Prosody (XMPP) a aussi été installé.

**Accès à distance et partage** : SSH par clé uniquement et partage Samba protégé par mot de passe.

| SSH : mot de passe désactivé | Partage vu depuis Windows |
|---|---|
| ![Configuration SSH](images/08-ssh-cle-seule.png) | ![Partage Samba](images/09-partage-samba.png) |

## Ce que j'en retiens

- **Un annuaire, plusieurs usages.** Le même utilisateur `ibra` est reconnu par LDAP, Kerberos et RADIUS.
- **Les droits sur les fichiers comptent.** Pour accepter les tickets, LDAP doit être autorisé à lire sa clé Kerberos.
- **On teste après chaque étape.** L'annuaire, Kerberos, RADIUS et le DNS ont été vérifiés l'un après l'autre : en cas de panne, on sait où chercher.

## Limites

- La centralisation concerne LDAP, Kerberos et RADIUS. La messagerie, la téléphonie et Samba gardent leurs propres comptes.
- RADIUS a été testé en ligne de commande, pas avec une vraie borne Wi-Fi ni un commutateur.
- Dans la capture du rapport, la messagerie vocale se déclenche, mais il lui manque un fichier audio.
- Le filtrage du spam et la connexion à Prosody sont configurés, sans test montré dans le rapport.
- FreeRADIUS interroge l'annuaire sans chiffrement (`start_tls = no`). Ici, les deux services sont sur la même machine ; ce serait à corriger sur un vrai réseau.

## Contenu du dépôt

```
services-reseaux-ldap-kerberos-radius/
├── README.md
├── docs/      le rapport complet en PDF
└── images/    9 captures tirées du rapport
```

## Technologies

Ubuntu · OpenLDAP · Kerberos · FreeRADIUS · BIND9 · Asterisk · iRedMail · Postfix · Dovecot · Roundcube · Sieve · Prosody · OpenSSH · Samba · UFW

## Auteur

**Ibrahima FALL**, ingénieur réseaux et systèmes · [Portfolio](https://ibrahima-fall-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/ibrahimafall-srt)

## Licence

Contenu rédactionnel : tous droits réservés.

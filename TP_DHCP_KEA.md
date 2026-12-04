# DHCP Kea

**Assiatou Badiane** — 12/03/2026

---

## Introduction

Le protocole DHCP (Dynamic Host Configuration Protocol) permet d'attribuer automatiquement aux équipements d'un réseau les paramètres nécessaires à leur communication, notamment une adresse IP, un masque de sous-réseau, une passerelle et des serveurs DNS.

Dans ce TP, nous utilisons **Kea DHCPv4**, un serveur DHCP moderne dont la configuration repose sur le format JSON. Kea permet également de stocker les baux dans une base de données et d'administrer le service à l'aide d'une API de contrôle.

L'objectif est de mettre en place le service DHCP, de préparer un sous-réseau et une réservation d'adresse, puis d'étudier le stockage des baux dans MySQL et leur consultation à distance.

---

## 1. Installation des paquets nécessaires

La première étape consiste à installer le serveur DHCPv4 Kea ainsi que MariaDB et les outils d'administration de Kea. MariaDB sera utilisé comme moteur de stockage des baux.

```bash
sudo apt update
sudo apt install kea-dhcp4-server mariadb-server kea-admin -y
```

Après l'installation, l'état du service peut être contrôlé avec `systemctl`. Le service doit apparaître comme actif pour que le serveur DHCP puisse répondre aux requêtes des clients.

```text
assiatou07@debian:~$ sudo systemctl status kea-dhcp4-server
● kea-dhcp4-server.service - Kea IPv4 DHCP daemon
     Loaded: loaded (/lib/systemd/system/kea-dhcp4-server.service; enabled; ...)
     Active: active (running) since Fri 2026-11-27 15:28:14 GMT; 2min 31s ago
       Docs: man:kea-dhcp4(8)
   Main PID: 3560 (kea-dhcp4)
      Tasks: 5 (limit: 2276)
     Memory: 15.1M
        CPU: 350ms
     CGroup: /system.slice/kea-dhcp4-server.service
             └─3560 /usr/sbin/kea-dhcp4 -c /etc/kea/kea-dhcp4.conf
```

*Figure 1 — Installation des paquets et état du service Kea (capture du TP).*

---

## 2. Configuration du serveur DHCP Kea

Le fichier principal de configuration du serveur DHCPv4 est `/etc/kea/kea-dhcp4.conf`. Il est écrit en JSON. Il permet notamment de définir l'interface réseau d'écoute, le sous-réseau, la plage d'adresses distribuées et les paramètres de durée des baux.

Dans la configuration présentée, le serveur écoute sur l'interface `enp0s3`. Le sous-réseau utilisé est `192.168.10.0/24`. Le pool d'adresses doit être choisi à l'intérieur de ce réseau, en veillant à exclure les adresses déjà utilisées par les équipements et l'adresse du serveur.

Une **réservation** permet d'associer une adresse IP précise à un équipement à partir de son adresse MAC. Ainsi, lorsque cet équipement effectue une demande DHCP, Kea peut lui proposer l'adresse qui lui a été réservée. La réservation est définie dans la configuration du sous-réseau à l'aide d'un identifiant matériel (`hw-address`) et d'une adresse IP (`ip-address`).

---

## 3. Validation de la configuration et redémarrage

Avant de redémarrer le serveur, il est important de vérifier que le fichier JSON ne contient pas d'erreur de syntaxe. Cette vérification est réalisée avec la commande suivante :

```bash
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

Lorsque la configuration est valide, le service peut être redémarré avec `systemctl`. Son état est ensuite contrôlé afin de vérifier que le démon Kea fonctionne.

```bash
sudo systemctl restart kea-dhcp4-server
sudo systemctl status kea-dhcp4-server
```

```text
root@debian:/etc/kea# kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
2026-11-27 16:09:14.076 INFO  [kea-dhcp4.hosts] HOSTS_BACKENDS_REGISTERED the following host backend types are available: mysql postgresql
2026-11-27 16:09:14.077 INFO  [kea-dhcp4.dhcpsrv] DHCPSRV_CFGMGR_ADD_IFACE listening on interface enp0s3
2026-11-27 16:09:14.077 INFO  [kea-dhcp4.dhcpsrv] DHCPSRV_CFGMGR_SOCKET_TYPE_DEFAULT "dhcp-socket-type" not specified , using default socket type raw
2026-11-27 16:09:14.078 INFO  [kea-dhcp4.dhcpsrv] DHCPSRV_CFGMGR_NEW_SUBNET4 a new subnet has been added to configuration: 192.168.10.0/24 with params: t1=900, t2=1800, valid-lifetime=3600
```

*Figure 2 — Test de syntaxe de la configuration Kea.*

---

## 4. Préparation de la base de données MariaDB

Pour permettre à Kea d'enregistrer les baux DHCP dans une base de données, une base dédiée et un compte utilisateur sont créés dans MariaDB. Des privilèges sont ensuite accordés à cet utilisateur sur la base `kea`.

```sql
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY 'mot_de_passe';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
FLUSH PRIVILEGES;
```

*Figure 3 — Création de la base de données et de l'utilisateur Kea.*

---

## 5. Autorisation et initialisation du schéma Kea

Selon la configuration de MariaDB, l'option `log_bin_trust_function_creators` peut être activée pour autoriser la création des fonctions nécessaires à l'initialisation du schéma.

```sql
SET GLOBAL log_bin_trust_function_creators = 1;
SHOW VARIABLES LIKE 'log_bin_trust_function_creators';
```

```text
+---------------------------------+-------+
| Variable_name                   | Value |
+---------------------------------+-------+
| log_bin_trust_function_creators | ON    |
+---------------------------------+-------+
1 row in set (0,009 sec)
```

Le schéma de la base est ensuite créé à l'aide de l'outil `kea-admin`. Cette commande installe les tables utilisées par Kea pour gérer les informations DHCP.

```bash
kea-admin db-init mysql -u kea -p -n kea
```

### 5.3 Initialisation du schéma avec kea-admin

```bash
kea-admin db-init mysql -u kea -p <mot_de_passe> -n kea
```

Tables obtenues dans la base `kea` (`show tables;`) :

```text
dhcp4_audit
dhcp4_audit_revision
dhcp4_client_class
dhcp4_client_class_dependency
dhcp4_client_class_order
dhcp4_client_class_server
dhcp4_global_parameter
dhcp4_global_parameter_server
dhcp4_option_def
dhcp4_option_def_server
dhcp4_options
dhcp4_options_server
dhcp4_pool
dhcp4_server
dhcp4_shared_network
dhcp4_shared_network_server
...
```

*Figure 4 — Initialisation du schéma et affichage des tables créées.*

---

## 6. Stockage des baux dans MySQL

La table `lease4` est particulièrement importante pour le DHCPv4. Elle contient les informations relatives aux baux IPv4, notamment l'adresse attribuée, l'adresse matérielle du client, la durée de validité, la date d'expiration et l'état du bail.

| Field | Type | Null | Key | Default |
|---|---|---|---|---|
| address | int(10) unsigned | NO | PRI | NULL |
| hwaddr | varbinary(20) | YES | MUL | NULL |
| client_id | varbinary(128) | YES | MUL | NULL |
| valid_lifetime | int(10) unsigned | YES | | NULL |
| expire | timestamp | YES | MUL | NULL |
| subnet_id | int(10) unsigned | YES | MUL | NULL |
| fqdn_fwd | tinyint(1) | YES | | NULL |
| fqdn_rev | tinyint(1) | YES | | NULL |
| hostname | varchar(255) | YES | MUL | NULL |
| state | int(10) unsigned | YES | MUL | 0 |
| user_context | text | YES | | NULL |

*Figure 5 — Structure de la table `lease4` dans la base Kea (11 lignes).*

Pour utiliser MySQL comme backend des baux, le bloc `lease-database` est renseigné dans le fichier `kea-dhcp4.conf`. Il précise le type de base de données, son nom, l'utilisateur, le mot de passe, l'hôte et le port de connexion.

```json
{
"Dhcp4": {
    "interfaces-config": {
      "interfaces": [
        "enp0s3"
      ]
    },

    "lease-database": {
      "type": "mysql",
      "name": "kea",
      "user": "kea",
      "password": "<mot_de_passe>",
      "host": "localhost",
      "port": 3306
    },

    "valid-lifetime": 3600,
    "renew-timer": 900,
    ...
```

*Figure 6 — Paramétrage du backend MySQL dans le fichier de configuration.*

---

## 7. Vérification du service et exploitation DHCP

Après la configuration du backend, le service Kea est redémarré et son état est contrôlé. La commande `systemctl status` permet notamment de vérifier que le démon est actif.

```text
root@debian:/etc/kea# systemctl status kea-dhcp4-server
● kea-dhcp4-server.service - Kea IPv4 DHCP daemon
     Loaded: loaded (/lib/systemd/system/kea-dhcp4-server.service; ...)
     Active: active (running) since Fri 2026-12-04 06:00:25 GMT
       Docs: man:kea-dhcp4(8)
   Main PID: 6233 (kea-dhcp4)
      Tasks: 5 (limit: 2276)
     Memory: 3.9M
        CPU: 621ms
     CGroup: /system.slice/kea-dhcp4-server.service
             └─6233 /usr/sbin/kea-dhcp4 -c /etc/kea/kea-dhcp4.conf
```

*Figure 7 — État actif du service kea-dhcp4-server.*

---

## 8. Vérifications fonctionnelles du DHCP

### 8.1. Observation du cycle DORA avec Wireshark

Le fonctionnement normal d'une attribution DHCP repose sur quatre échanges, connus sous le nom de **DORA** :

- **Discover** : le client diffuse une demande pour rechercher un serveur DHCP.
- **Offer** : le serveur propose une adresse IP disponible.
- **Request** : le client demande officiellement l'adresse proposée.
- **Acknowledgement (ACK)** : le serveur confirme l'attribution du bail.

Pour observer ces échanges, une capture réseau est lancée dans Wireshark sur l'interface concernée. Le filtre `bootp` permet d'isoler les paquets DHCP et de suivre les quatre messages du cycle.

### 8.2. Vérification de la réservation par adresse MAC

Le client dont l'adresse MAC est déclarée dans la réservation doit recevoir l'adresse IP associée à cette réservation. Pour contrôler le comportement, le client renouvelle sa demande DHCP et l'adresse obtenue est comparée à l'adresse fixée dans la configuration.

### 8.3. Consultation des baux avec l'API REST

Kea Control Agent permet d'envoyer des commandes d'administration au serveur. La commande `lease4-get-all` sert à demander la liste des baux IPv4. Une requête HTTP POST est envoyée à l'API locale du Control Agent, généralement sur le port 8000 lorsque celui-ci est configuré avec cette valeur.

```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{ "command": "lease4-get-all", "service": [ "dhcp4" ] }' \
  http://127.0.0.1:8000/
```

La réponse de l'API permet de consulter les baux connus par Kea. Pour confirmer l'utilisation du backend MySQL, le bail du client réservé doit être retrouvé dans les informations retournées et correspondre à l'adresse MAC et à l'adresse IP attendues.

---

## Conclusion

Ce TP présente les principales étapes de déploiement d'un serveur DHCP Kea : installation des paquets, configuration du service, validation de la syntaxe et préparation d'un stockage des baux dans MariaDB. L'initialisation du schéma met en place les tables nécessaires, dont `lease4`, qui conserve les informations relatives aux attributions IPv4.

Kea reprend le principe du protocole DHCP et de son cycle DORA, tout en apportant une configuration JSON, un backend de base de données et une interface de contrôle permettant l'administration du service.

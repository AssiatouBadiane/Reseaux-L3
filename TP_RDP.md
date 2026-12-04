# RDP

**Assiatou Badiane**
*27/11/2026*

## Configuration et utilisation de Remote Desktop Protocol (RDP)

## 1. Introduction

Ce TP a pour but de configurer et d'utiliser le protocole RDP (Remote Desktop Protocol, port TCP 3389) afin d'accéder à distance et de manière sécurisée à un ordinateur Windows, depuis un client Windows et depuis un client Linux. Il montre aussi comment donner un accès RDP à une machine virtuelle grâce à VirtualBox.

## 2. Environnement de travail

Le serveur RDP est un PC physique sous Windows 11 Pro, une édition compatible avec le Bureau à distance. Le client est une machine virtuelle Debian qui tourne sous VirtualBox 7.1.4 (r165100), avec l'Extension Pack 7.1.4, et qui utilise Remmina pour se connecter.

La VM dispose de deux cartes réseau : la première en NAT pour accéder à Internet, la seconde en accès par pont pour communiquer avec le réseau local, via l'interface `enp0s8`. La connexion se fait avec le compte `userrdp`, qui est autorisé à utiliser le Bureau à distance.

## Partie 1 : Activer le Bureau à distance sur le serveur Windows

1. **Vérification de la version :** Paramètres > Système > Informations système. L'édition est Windows 11 Pro, donc compatible avec le rôle de serveur RDP (l'édition Famille ne l'est pas).
2. **Activation du Bureau à distance :** Paramètres > Système > Bureau à distance, option activée. Le nom du PC et son adresse IPv4 (commande `ipconfig`) sont notés pour la connexion.
3. **Accès des utilisateurs :** par défaut, seuls les administrateurs peuvent se connecter. Le compte **userrdp** a été ajouté dans « Sélectionner les utilisateurs pouvant utiliser le Bureau à distance ».
4. **Pare-feu :** dans le Pare-feu Windows Defender, les règles « Bureau à distance » sont autorisées sur les réseaux privé et public.

*Spécifications Windows constatées :*

| Paramètre | Valeur |
|---|---|
| Édition | Windows 11 Professionnel |
| Version | 26H2 |
| Installé le | 03/03/2025 |
| Build du système d'exploitation | 26300.10075 |
| Pack de fonctionnalités | Pack d'expérience de fonctionnalités Windows 1000.26100.505.0 |

*Fenêtre « Utilisateurs du Bureau à distance » : le compte userrdp a été ajouté à la liste des utilisateurs autorisés.*

*Règles de pare-feu : « Bureau à distance » et « Bureau à distance (WebSocket) » autorisées sur les profils Domaine, Privé et Public.*

## Partie 2 : Connexion depuis un client Windows

*Cette partie a été réalisée avec mon binôme.*

**Procédure :** ouvrir `mstsc` (Win+R), saisir l'adresse IP du serveur dans le champ Ordinateur, cliquer sur **Se connecter**, puis saisir les identifiants de `userrdp`. Les options de « Afficher les options » seront testées :
- **Affichage** (résolution, profondeur de couleur)
- **Ressources locales** (presse-papiers, lecteurs locaux pour le transfert de fichiers)
- **Expérience** (qualité selon la bande passante)

*Capture : connexion à `10.7.25.0:3389`, message indiquant que l'utilisateur `user_rdp` est déjà connecté et demandant confirmation pour le déconnecter et poursuivre la connexion.*

## Partie 3 : Connexion depuis un client Linux (Debian)

### 5.1 Préparation du réseau de la VM

La VM Debian n'avait pas accès à Internet, ce qui empêchait l'installation de Remmina. Le problème a été résolu en utilisant deux adaptateurs : l'adaptateur 1 en NAT (accès Internet pour `apt`) et l'adaptateur 2 en accès par pont (même réseau local que le serveur Windows). Le ping vers `8.8.8.8` restait bloqué par le NAT de VirtualBox, mais le test `curl` a confirmé que la connexion Internet fonctionnait.

### 5.2 Installation de Remmina

```bash
sudo apt update
sudo apt install remmina remmina-plugin-rdp
```

```
assiatou07@debian:$ sudo apt install remmina remmina-plugin-rdp
Lecture des listes de paquets... Fait
Construction de l'arbre des dépendances... Fait
Lecture des informations d'état... Fait
Les paquets supplémentaires suivants seront installés :
  libavahi-ui-gtk3-0 libfreerdp-client2-2 libssh-4 libvncclient1
  remmina-common remmina-plugin-secret remmina-plugin-vnc
Paquets suggérés :
  remmina-plugin-exec remmina-plugin-kwallet remmina-plugin-python
  remmina-plugin-www remmina-plugin-x2go
Les NOUVEAUX paquets suivants seront installés :
  libavahi-ui-gtk3-0 libfreerdp-client2-2 libssh-4 libvncclient1 remmina
  remmina-common remmina-plugin-rdp remmina-plugin-secret remmina-plugin-vnc
0 mis à jour, 9 nouvellement installés, 0 à enlever et 4 non mis à jour.
Il est nécessaire de prendre 1 646 ko dans les archives.
Après cette opération, 6 951 ko d'espace disque supplémentaires seront utilisés.
Souhaitez-vous continuer ? [O/n] O
```

### 5.3 Configuration de la connexion

Dans Remmina : **Nouvelle connexion**, protocole **RDP - Remote Desktop Protocol**, serveur = IP du serveur Windows, utilisateur `userrdp` et son mot de passe, puis « **Enregistrer et se connecter** ». Le certificat du serveur a été accepté.

*Détails du certificat affichés par Remmina :*

```
Sujet : CN = VERACLIENT.vera.test
Émetteur : CN = VERACLIENT.vera.test
Empreinte : 04:2a:91:af:90:0a:96:c3:35:50:3b:12:6f:d7:d4:57:e3:7f:2b:97:e6:f0:07:4a:e0:d2:bc:d2:04:1b:cf:4e

Accepter le certificat ?
[Oui]  [Non]
```

### 5.4 Test

La connexion s'est établie. Comme Windows n'autorise qu'une session active à la fois, un message a demandé de confirmer la déconnexion de l'utilisateur local ; il a fallu cliquer rapidement sur **Oui**. Le Bloc-notes a ensuite été ouvert dans le bureau distant et un fichier a été créé sur le profil `userrdp`, ce qui prouve que les actions s'exécutent sur le serveur Windows et non sur Debian.

## Partie 4 : RDP sous VirtualBox

Le serveur RDP de VirtualBox (VRDE) permet d'accéder à l'écran d'une VM à distance.

1. **Extension Pack :** l'onglet Bureau à distance était grisé. Installation de l'Extension Pack 7.1.4 (même version que VirtualBox) via **Fichier > Outils > Extension Pack Manager**, sur le PC Windows.
2. **Configuration de la VM (éteinte) :** Configuration > Affichage > Bureau à distance, option **Activer le serveur** cochée, port **3390** (le port 3389 est déjà utilisé par le Bureau à distance de Windows), méthode d'authentification **Null** comme dans le TP.
3. **Connexion :** démarrage de la VM, puis `mstsc` depuis Windows avec l'adresse `IP_du_PC_physique:3390`. L'adresse utilisée est celle de la machine physique, pas celle de la VM.
4. **Résultat :** l'écran de la VM Debian s'affiche dans la fenêtre du client RDP.

*Capture de la configuration VirtualBox (onglet Affichage > Bureau à distance) :*

| Paramètre | Valeur |
|---|---|
| Activer le serveur | ✓ |
| Port serveur | 3390 |
| Security Method | TLS |
| Méthode d'authentification | Aucune |
| Délai d'attente d'authentification | 5000 |
| Autoriser des connexions multiples | ☐ |

## 6. Difficultés rencontrées et solutions

- **Debian sans accès Internet**, dû à une mauvaise configuration des adaptateurs réseau. Résolu en mettant l'adaptateur 1 en NAT et l'adaptateur 2 en accès par pont. Le ping vers `8.8.8.8` échouait parce que le NAT de VirtualBox bloque l'ICMP ; un test avec `curl` a fonctionné, confirmant que la connexion était bonne.
- **Erreur de session (0x708)** : venait de l'utilisation d'un compte déjà ouvert sur le PC. Elle a disparu en utilisant un compte distinct, `userrdp`.
- **Message « Un autre utilisateur est connecté »** : apparaît parce que Windows Pro n'autorise qu'une seule session active à la fois. Il faut alors cliquer rapidement sur **Oui**.
- **Bureau à distance grisé dans VirtualBox** : causé par l'absence de l'Extension Pack. Son installation (version 7.1.4) a réglé le problème.
- **Conflit de port** : le port 3389 était déjà utilisé par le RDP de Windows. Le serveur VirtualBox a donc été configuré sur le port **3390** pour éviter le conflit.

## Conclusion

Ce TP nous a permis de configurer un serveur RDP sous Windows 11 Pro, de s'y connecter depuis un client Linux (Remmina) et d'exposer une machine virtuelle via le serveur RDP de VirtualBox. Il a aussi montré l'importance de la configuration réseau (NAT et pont), de la gestion des ports et de la sécurisation de l'accès distant.

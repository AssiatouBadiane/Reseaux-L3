# SSH

**Assiatou Badiane**

## Introduction

SSH (Secure Shell) est un protocole qui permet d'accéder à distance à une machine de manière sécurisée. Ce TP consiste à installer et vérifier un serveur SSH, à établir une connexion depuis un client, à manipuler des clés SSH et à créer un tunnel SSH.

## 1. Installation et vérification du serveur SSH

Sur la machine Debian, la commande `apt policy openssh-server` permet de vérifier l'installation du paquet OpenSSH Server. Le service est démarré avec `service ssh start`, puis son état est contrôlé avec `service ssh status`. Le résultat indique que le service est actif.

*Installation : service SSH actif*

```
root@debian:~# service ssh start
root@debian:~# service ssh status
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; enabled;
     Active: active (running) since Fri 2026-11-13 02:45:19 GMT
       Docs: man:sshd(8)
             man:sshd_config(5)
   Main PID: 5262 (sshd)
      Tasks: 1 (limit: 2278)
```

La commande `netstat -anp | grep -w 22` permet ensuite de vérifier que le port 22, utilisé par défaut par SSH, est bien en écoute.

*Vérification du port 22 en écoute*

```
root@debian:~# netstat -anp | grep -w 22
tcp        0      0 0.0.0.0:22              0.0.0.0:*
5262/sshd: /usr/sbi
tcp6       0      0 :::22                   :::*
5262/sshd: /usr/sbi
tcp6       0      0 ::1:33756               ::1:22
4119/ssh
tcp6       0      0 ::1:22                  ::1:41456
10875/sshd: assiato
tcp6       0      0 ::1:22                  ::1:33756
4120/sshd: assiatou
tcp6       0      0 ::1:41456               ::1:22
10873/ssh
```

## 2. Connexion SSH depuis le client

Depuis le client Windows, la connexion au serveur Debian est réalisée avec la commande suivante :

```
ssh assiatou07@192.168.1.160
```

Lors de la première connexion, le client demande de confirmer l'empreinte de la clé de l'hôte. Après confirmation et saisie du mot de passe, le terminal distant s'ouvre sous le compte `assiatou07`. Les captures montrent la demande de confirmation et l'ouverture de la session.

*Connexion du client Windows au serveur Debian*

```
C:\Users\LENOVO>ssh assiatou07@192.168.1.160
The authenticity of host '192.168.1.160 (192.168.1.160)' can't be established.
ED25519 key fingerprint is SHA256:3ln64gXhpdkWZNY7lXsNm/Xq0km
RrtVvRc4vOZ6wTNY.
This host key is known by the following other names/addresses:
    C:\Users\LENOVO/.ssh/known_hosts:4: 172.20.10.5
    C:\Users\LENOVO/.ssh/known_hosts:7: 10.106.103.104
    C:\Users\LENOVO/.ssh/known_hosts:9: 192.168.25.239
    C:\Users\LENOVO/.ssh/known_hosts:11: 192.168.1.147
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
```

*Ouverture réussie de la session distante*

```
permitted by applicable law.
Last login: Sat Nov 14 01:44:02 2026 from ::1
Script démarré, le fichier journal de sortie est « /home/assiatou07/intervention.log ».
assiatou07@debian:~$
```

## 3. Génération et transfert des clés SSH

Une paire de clés RSA est générée avec la commande `ssh-keygen -t rsa`. Elle comprend une clé privée (`id_rsa`), qui doit rester confidentielle, et une clé publique (`id_rsa.pub`), qui peut être transférée.

*Génération de la paire de clés RSA*

```
root@debian:~# ssh-keygen -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/root/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /root/.ssh/id_rsa
Your public key has been saved in /root/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:3fHIBTK2IZGZAgXcFJXxqjckLXCAOlH5cH40FrfZ0C8 root@debi
The key's randomart image is:
+---[RSA 3072]----+
| ..++*=+BO= .    |
|. + o.*.=0.= .   |
| o =.o.oo +..  . |
|o  oo.. oEo.=    |
|.  .o S ..+ .    |
|      =          |
```

La commande `scp` est utilisée pour copier le fichier `id_rsa.pub` vers la machine cliente. La capture confirme le transfert du fichier.

*Transfert de la clé publique avec scp*

```
Warning: Permanently added '192.168.1.160' (ED25519) to the l
assiatou07@192.168.1.160's password:
id_rsa.pub                               100%  565    81.
root@debian:~/.ssh#
```

Pour une connexion sans mot de passe du client vers le serveur, la clé publique du client doit être ajoutée au fichier `~/.ssh/authorized_keys` du compte sur le serveur. Il faut ensuite tester une nouvelle connexion SSH.

## 4. Tunnel SSH en ligne de commande

La redirection de port est lancée depuis le client avec la commande :

```
ssh -L 1024:127.0.0.1:80 assiatou07@192.168.1.160
```

Cette commande redirige le port local 1024 du client vers le port 80 de la machine distante, sur son interface locale `127.0.0.1`. La capture montre que la connexion SSH avec redirection de port s'ouvre correctement.

*Ouverture de la session avec redirection de port SSH*

```
C:\Users\LENOVO>ssh -L 1024:127.0.0.1:80 assiatou07@192.168.1.160
Linux debian 6.1.0-41-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1
.158-1 (2025-11-09) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Mon Nov 16 23:26:08 2026 from 192.168.1.160
Script démarré, le fichier journal de sortie est « /home/assiatou07/intervention.log ».
assiatou07@debian:~$
```

Pour vérifier le fonctionnement complet du tunnel, un serveur Web doit être actif sur le port 80 du serveur distant. Depuis le client, il faut alors ouvrir `http://127.0.0.1:1024` dans un navigateur.

## Conclusion

Ce TP a permis d'installer et de vérifier le service OpenSSH sur Debian, puis d'établir une connexion distante depuis un client Windows. Une paire de clés RSA a été générée et la clé publique a été transférée. Enfin, une session SSH avec redirection de port a été ouverte.

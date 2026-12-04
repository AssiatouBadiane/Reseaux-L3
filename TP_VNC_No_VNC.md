# TP VNC / noVNC

**Assiatou Badiane** — Réseaux — 25/11/2026

---

## Introduction

Ce TP a pour but de mettre en place une prise de contrôle à distance d'une machine Linux avec **VNC**, puis de la sécuriser avec un **tunnel SSH**. Dans un second temps, on rend le bureau accessible depuis un simple **navigateur web** grâce à **noVNC**.

## Environnement de travail

| Élément | Valeur |
|---|---|
| Serveur VNC | Machine virtuelle Debian (VirtualBox), utilisateur root pour VNC |
| Client | PC Windows (hôte de la VM) |
| Logiciels VNC | TigerVNC, RealVNC Connect Viewer |
| Bureau | XFCE |
| Clients testés | RealVNC Viewer, TigerVNC Viewer, navigateur web (noVNC) |

---

## Partie 1 : Installation et configuration du serveur VNC

### 3.1 Mise à jour et installation

Commandes exécutées en root :

```bash
apt update && apt upgrade -y
apt install tigervnc-standalone-server -y
apt install xfce4 xfce4-goodies -y
```

*(Capture d'écran : fin de l'installation de xfce4 et xfce4-goodies.)*

### 3.2 Initialisation du serveur

Le sujet utilise `vncserver :1` (port 5901). Sur notre machine, cette commande affichait « A X11 server is already running » : le display `:1` était déjà occupé par la session graphique Debian. Nous avons donc utilisé le display `:2`, qui correspond au port **5902**.

```bash
vncserver :2
```

Le mot de passe VNC a été défini avec la commande `vncpasswd`.

```text
root@debian:~# vncserver :1
A X11 server is already running for display :1 on machine debian.debian.sn.
root@debian:~# vncserver :2

You will require a password to access your desktops.

Password:
Verify:
Would you like to enter a view-only password (y/n)? n
A view-only password is not used

New Xtigervnc server 'debian.debian.sn:2 (root)' on port 5902 for display :2.
```

### 3.3 Arrêt du serveur et fichier xstartup

```bash
vncserver -kill :2
nano ~/.vnc/xstartup
chmod +x ~/.vnc/xstartup
```

Contenu du fichier `xstartup` :

```bash
#!/bin/bash
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
xrdb $HOME/.Xresources
exec startxfce4
```

Par rapport au sujet, on a ajouté deux lignes `unset` (pour éviter que XFCE se rattache à la session GNOME déjà ouverte) et remplacé `startxfce4 &` par `exec startxfce4` (pour que le script reste actif tant que XFCE tourne).

### 3.4 Relance du serveur

Sur Debian, TigerVNC n'accepte par défaut que les connexions locales (127.0.0.1). Pour la Partie 2 (connexion directe depuis le PC), on a relancé le serveur avec l'option `-localhost no` :

```bash
rm -f /tmp/.X2-lock /tmp/.X11-unix/X2
vncserver :2 -localhost no
ss -tlnp | grep 5902
```

```text
LISTEN 0  5   0.0.0.0:5902   0.0.0.0:*   users:(("Xtigervnc",pid=6969,fd=9))
LISTEN 0  5   [::]:5902      [::]:*      users:(("Xtigervnc",pid=6969,fd=10))
```

### Problèmes rencontrés dans cette partie

| Problème | Cause | Solution |
|---|---|---|
| Display `:1` déjà utilisé | La session graphique Debian l'occupe | Utiliser `:2` (port 5902) |
| Le serveur se fermait aussitôt (« exited too early ») | Fichier `xstartup` absent | Création du fichier `xstartup` |
| Écran noir et message « dbus-launch a échoué » | Paquet `dbus-x11` manquant | `apt install dbus-x11 -y` |

```text
root@debian:~# which dbus-launch
/usr/bin/dbus-launch
```

---

## Partie 2 : Connexion depuis la machine cliente

Le client VNC a été installé sur le PC Windows (RealVNC Viewer, puis TigerVNC Viewer pour les tests).

La connexion directe se fait avec l'adresse de la VM et le port :

```text
172.20.10.5:5902
```

Avec la version récente de RealVNC, il n'y a plus de menu « File > New connection » : l'adresse se saisit directement dans la barre en haut de la fenêtre.

*(Captures d'écran : installation de RealVNC Connect Viewer 8.6.2, écran noir avec l'erreur dbus-launch, puis bureau XFCE affiché après correction.)*

J'ai aussi testé l'ouverture du gestionnaire de fichiers, des paramètres et d'un terminal : tout fonctionne.

### Problèmes rencontrés dans cette partie

- **Erreur 10061 « connexion refusée activement »** : le serveur VNC n'était plus lancé. Il a suffi de le relancer et de vérifier avec `Test-NetConnection 172.20.10.5 -Port 5902` (résultat `True`).
- **Écran noir** : voir la partie 3.4 (installation de `dbus-x11`).

---

## Partie 3 : Sécurisation avec un tunnel SSH

La connexion VNC directe n'est pas chiffrée. Pour la sécuriser, on referme le port VNC au réseau (écoute locale uniquement) et on passe par un tunnel SSH.

### 5.1 Fermer VNC au réseau

```bash
vncserver -kill :2
rm -f /tmp/.X2-lock /tmp/.X11-unix/X2
vncserver :2 -localhost yes
ss -tlnp | grep 5902
```

```text
LISTEN 0  5   127.0.0.1:5902   0.0.0.0:*   users:(("Xtigervnc",pid=10567,fd=9))
LISTEN 0  5   [::1]:5902       [::]:*      users:(("Xtigervnc",pid=10567,fd=10))
```

### 5.2 Création du tunnel (sur le PC, PowerShell)

```powershell
ssh -L 5902:localhost:5902 assiatou07@172.20.10.5
```

La fenêtre doit rester ouverte pendant toute la session : le tunnel n'existe que tant qu'elle l'est.

### 5.3 Connexion via le tunnel

Dans le client VNC, on se connecte à `localhost:5902` au lieu de l'IP de la VM. L'avertissement « Unencrypted connection » apparaît encore : c'est normal, le client ne voit que la partie locale, et le chiffrement est assuré par SSH.

### 5.4 Vérification du chiffrement

Les journaux SSH de la VM confirment que la connexion est passée par SSH :

```bash
journalctl -u ssh -n 20 --no-pager
```

La ligne obtenue est `Accepted publickey for assiatou07 from 172.20.10.2`. L'authentification s'est faite par clé publique (au lieu du mot de passe indiqué dans le sujet), ce qui est même plus sûr, donc je l'ai laissée comme ça.

---

## TP noVNC : accès par navigateur web

### 6.1 Installation de noVNC et Websockify

```bash
apt install git python3-pip -y
cd /opt
git clone https://github.com/novnc/noVNC.git
cd /opt/noVNC
apt install websockify -y
```

Le sujet installe Websockify avec `pip3`. Sur Debian récent, pip refuse souvent d'installer des paquets système (erreur « externally-managed-environment »). On a donc utilisé le paquet Debian : `apt install websockify`.

```text
root@debian:/opt/noVNC# which websockify
/usr/bin/websockify
```

### 6.2 Serveur VNC

La configuration du serveur VNC et du fichier `xstartup` (Étape 2 du sujet) avait déjà été faite en Partie 1, avec la session `:2`. On vérifie simplement qu'il écoute en local :

```bash
ss -tlnp | grep 5902
```

### 6.3 Lancement de noVNC

```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```

Le sujet utilise le port 5901, nous 5902. Le terminal doit rester ouvert.

```text
Warning: could not find self.pem
Using installed websockify at /usr/bin/websockify
Starting webserver and WebSockets proxy on port 6080
WebSocket server settings:
  - Listen on :6080
  - Web server. Web root: /opt/noVNC
  - No SSL/TLS support (no cert file)
  - proxying from :6080 to localhost:5902

Navigate to this URL:

    http://debian:6080/vnc.html
```

### 6.4 Accès depuis le navigateur

URL : <http://172.20.10.5:6080/vnc.html>

*(Captures d'écran : page noVNC avec l'avertissement « Lancer sans HTTPS n'est pas recommandé », puis bureau XFCE affiché dans le navigateur.)*

### 6.5 Sécurisation avec un tunnel SSH

Sur le PC :

```powershell
ssh -L 6080:localhost:6080 assiatou07@172.20.10.5
```

Puis dans le navigateur : <http://localhost:6080/vnc.html>

**Problème :** le navigateur n'affichait rien. Le test `ss -tlnp | grep -E '5902|6080'` ne montrait que le port 5902 : `novnc_proxy` s'était arrêté. Après l'avoir relancé, la page s'est ouverte. Le tunnel SSH n'était pas en cause.

---

## Étape 6 : Tests et vérifications

### 7.1 Test de connexion

Dans le bureau affiché par noVNC, on a testé le gestionnaire de fichiers, les paramètres, une application et un terminal. Tout fonctionne.

### 7.2 Stabilité du service (redémarrage)

Après un redémarrage de la machine, VNC et noVNC ne repartent pas automatiquement, car ils ont été lancés à la main. Il faut relancer `vncserver :2 -localhost yes` et `novnc_proxy`. Pour un démarrage automatique, on pourrait créer des services systemd.

### 7.3 Questions de réflexion

**Quelle est l'utilité de Websockify dans l'architecture de noVNC ?**
Un navigateur ne sait pas parler le protocole VNC, qui utilise du TCP brut. Websockify fait le pont : il reçoit les connexions WebSocket du navigateur et les transmet en TCP au serveur VNC, et inversement.

**Quelles sont les différences entre noVNC et les autres clients VNC standards ?**
noVNC est un client écrit en HTML5 et JavaScript qui fonctionne dans le navigateur, sans rien installer. Les clients standards (RealVNC, TigerVNC) sont des applications à installer sur le poste, qui se connectent directement au serveur VNC.

**Quels sont les avantages et inconvénients de noVNC par rapport à une application VNC native ?**

- **Avantages :** aucun logiciel à installer, fonctionne sur tout système ayant un navigateur, accès simple depuis n'importe quel poste.
- **Inconvénients :** performances et fonctionnalités plus limitées (transfert de fichiers, presse-papiers), un composant supplémentaire à maintenir (Websockify), et le trafic n'est pas chiffré sans tunnel SSH ou TLS.

---

## 8. Récapitulatif des adaptations par rapport au sujet

| Sujet | Notre version | Raison |
|---|---|---|
| Ubuntu | Debian | Système de la VM |
| `vncserver :1`, port 5901 | `vncserver :2`, port 5902 | Display `:1` déjà utilisé |
| `startxfce4 &` | `exec startxfce4` + deux `unset` | Éviter la fermeture de la session |
| Aucun paquet supplémentaire | `dbus-x11` | Corriger l'écran noir |
| Connexion directe sans option | `-localhost no` puis `-localhost yes` | Debian n'écoute qu'en local par défaut |
| `pip3 install websockify` | `apt install websockify` | pip bloqué sur Debian récent |
| Connexion SSH par mot de passe | Clé publique | Clé déjà configurée |

---

## Conclusion

Ce TP nous a permis de mettre en place un serveur VNC sur Debian avec TigerVNC et XFCE, d'y accéder depuis un client VNC, puis depuis un navigateur grâce à noVNC. Il a aussi montré que VNC seul n'est pas chiffré, et qu'un tunnel SSH permet de sécuriser l'accès en fermant le port VNC au réseau.

J'ai rencontré énormément de difficultés durant ce TP, notamment (disque saturé, réseau filtré, display occupé, écran noir), mais cela m'a permis de mieux comprendre le fonctionnement de VNC, de D-Bus et du réseau sous VirtualBox, et d'avoir des solutions si je rencontre à nouveau ces problèmes.

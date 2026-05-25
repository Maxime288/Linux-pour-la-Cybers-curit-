# 🐧 Linux pour la Cybersécurité

<div align="center">

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Security](https://img.shields.io/badge/Cybersecurity-Guide-red?style=for-the-badge&logo=hackthebox&logoColor=white)
![Niveau](https://img.shields.io/badge/Niveau-Débutant_→_Intermédiaire-blue?style=for-the-badge)

**Le guide de référence Linux pour les passionnés de cybersécurité.**  
Permissions, SSH, logs, iptables, fail2ban — tout ce qu'il faut savoir pour administrer et sécuriser un système Linux.

*Par [Maxime288](https://github.com/Maxime288)*

</div>

---

## 📋 Table des Matières

- [Pourquoi Linux en cybersécurité ?](#-pourquoi-linux-en-cybersécurité-)
- [Permissions Linux](#-permissions-linux)
- [chmod, chown & umask](#-chmod-chown--umask)
- [sudo & élévation de privilèges](#-sudo--élévation-de-privilèges)
- [Processus & surveillance](#-processus--surveillance)
- [systemd & services](#-systemd--services)
- [SSH — Accès distant sécurisé](#-ssh--accès-distant-sécurisé)
- [Logs système](#-logs-système)
- [iptables & pare-feu](#-iptables--pare-feu)
- [fail2ban — Protection contre le brute-force](#-fail2ban--protection-contre-le-brute-force)
- [Commandes essentielles cyber](#-commandes-essentielles-cyber)
- [Erreurs de sécurité fréquentes](#-erreurs-de-sécurité-fréquentes)
- [Labs & Exercices pratiques](#-labs--exercices-pratiques)
- [Ressources](#-ressources)
- [Lexique](#-lexique)

---

## 🐧 Pourquoi Linux en cybersécurité ?

Linux est **le système d'exploitation de référence** en cybersécurité. Que tu fasses du pentest offensif, de la défense, de l'administration système ou de la forensic, Linux est partout :

- **Kali Linux** — Distribution dédiée au pentest
- **Ubuntu / Debian** — Serveurs web, cloud, conteneurs
- **CentOS / RHEL** — Environnements d'entreprise
- **Parrot OS, BlackArch** — Alternatives à Kali

> 📊 **Pourquoi c'est critique :**
> - ~96% des serveurs web tournent sous Linux
> - Tous les grands cloud providers (AWS, Azure, GCP) utilisent Linux par défaut
> - La quasi-totalité des outils de cybersécurité sont natifs Linux
> - Les cibles d'attaques sont majoritairement des systèmes Linux

**Ce guide couvre :**
- Comment Linux gère la sécurité au niveau système
- Les outils d'administration et de surveillance
- Les erreurs de config qui ouvrent des vulnérabilités
- Les commandes à maîtriser absolument en cyber

---

## 🔐 Permissions Linux

### Le modèle UGO

Linux gère les permissions avec un modèle à 3 niveaux :

```
U → User  (Propriétaire du fichier)
G → Group (Groupe propriétaire)
O → Other (Tous les autres utilisateurs)
```

### Lire les permissions

```bash
ls -la /etc/passwd
```
```
-rw-r--r-- 1 root root 2847 jan 15 10:23 /etc/passwd
│││││││││
│││││││││─ Permissions "Other" : r-- (lecture seule)
│││││││││
││││││─── Permissions "Group" : r-- (lecture seule)
│││││
│││──── Permissions "User"  : rw- (lecture + écriture)
│
└────── Type : - (fichier), d (répertoire), l (lien symbolique)
```

### Les 3 types de permissions

| Lettre | Valeur | Sur fichier | Sur répertoire |
|--------|--------|-------------|----------------|
| `r` | 4 | Lire le contenu | Lister les fichiers |
| `w` | 2 | Modifier le fichier | Créer/supprimer des fichiers |
| `x` | 1 | Exécuter | Accéder au répertoire |
| `-` | 0 | Refusé | Refusé |

### Notation octale

```
rwx = 4+2+1 = 7
rw- = 4+2+0 = 6
r-- = 4+0+0 = 4
--- = 0+0+0 = 0

Exemples courants :
755 → rwxr-xr-x  (binaires, scripts)
644 → rw-r--r--  (fichiers de config)
600 → rw-------  (clés privées SSH !)
700 → rwx------  (répertoires privés)
777 → rwxrwxrwx  ❌ DANGER — éviter absolument
```

### Permissions spéciales

#### SUID (Set User ID) — ⚠️ Critique en sécurité

```bash
# Affichage : s à la place de x pour l'utilisateur
-rwsr-xr-x root root /usr/bin/passwd

# Le SUID permet d'exécuter un fichier avec les droits
# de son PROPRIÉTAIRE, pas de l'utilisateur courant.
# Si root possède un fichier SUID → exécution en root !

# Trouver tous les fichiers SUID sur le système
find / -perm -4000 -type f 2>/dev/null

# Vérifier si un binaire SUID est exploitable
# (GTFOBins est ta référence : https://gtfobins.github.io)
```

#### SGID (Set Group ID)

```bash
# Affichage : s à la place de x pour le groupe
-rwxr-sr-x root shadow /usr/bin/chage

# Exécution avec les droits du groupe propriétaire
find / -perm -2000 -type f 2>/dev/null
```

#### Sticky Bit

```bash
# Affichage : t à la place de x pour Other
drwxrwxrwt root root /tmp

# Sur un répertoire : seul le propriétaire peut supprimer ses fichiers
# Même si tout le monde a les droits d'écriture (utile pour /tmp)
```

### Fichiers sensibles et leurs permissions

```bash
# Fichiers critiques à surveiller
ls -la /etc/passwd    # -rw-r--r-- (644) — lecture pour tous
ls -la /etc/shadow    # -rw-r----- (640) — mots de passe hashés !
ls -la /etc/sudoers   # -r--r----- (440)
ls -la ~/.ssh/id_rsa  # -rw------- (600) — JAMAIS plus ouvert
```

---

## 🔧 chmod, chown & umask

### chmod — Changer les permissions

```bash
# Notation octale
chmod 755 script.sh       # rwxr-xr-x
chmod 600 cle_privee.pem  # rw------- (clé SSH)
chmod 644 config.txt      # rw-r--r--
chmod 000 secret.txt      # --------- (personne n'y accède)

# Notation symbolique
chmod u+x script.sh       # Ajouter exécution pour l'user
chmod g-w fichier.txt     # Retirer écriture pour le groupe
chmod o-rwx secret/       # Retirer tout pour les autres
chmod a+r public.txt      # Ajouter lecture pour tous (all)
chmod u=rw,g=r,o= cle.pem # Définir précisément (équivaut à 640)

# Récursif sur un répertoire
chmod -R 755 /var/www/html/
```

### chown — Changer le propriétaire

```bash
# Syntaxe : chown utilisateur:groupe fichier
chown root:root /etc/hosts
chown maxime:maxime ~/documents/
chown www-data:www-data /var/www/html/   # Serveur web Apache/Nginx

# Changer seulement l'utilisateur
chown maxime fichier.txt

# Changer seulement le groupe
chown :devops fichier.txt

# Récursif
chown -R maxime:maxime /home/maxime/
```

### umask — Permissions par défaut

Le `umask` définit les permissions **retirées** lors de la création de nouveaux fichiers.

```bash
# Voir le umask actuel
umask
# 0022 (valeur commune)

# Calcul des permissions effectives :
# Fichiers :     666 - 022 = 644 (rw-r--r--)
# Répertoires :  777 - 022 = 755 (rwxr-xr-x)

# umask plus restrictif (recommandé)
umask 027
# Fichiers :     666 - 027 = 640 (rw-r-----)
# Répertoires :  777 - 027 = 750 (rwxr-x---)

# Définir dans le profil
echo "umask 027" >> ~/.bashrc
```

---

## ⚡ sudo & Élévation de Privilèges

### Qu'est-ce que sudo ?

`sudo` (Substitute User DO) permet d'exécuter des commandes avec les privilèges d'un autre utilisateur (généralement root) sans se connecter en root directement.

```bash
# Exécuter une commande en root
sudo apt update

# Devenir root temporairement
sudo -i    # Shell root
sudo -s    # Shell root sans changer d'environnement

# Exécuter en tant qu'un autre utilisateur
sudo -u www-data whoami

# Voir ses propres droits sudo
sudo -l
```

### Le fichier /etc/sudoers

```bash
# NE JAMAIS éditer directement ! Utiliser visudo
sudo visudo

# Format de sudoers :
# utilisateur  hôte=(utilisateur_cible) commandes

# Accès root complet (dangereux)
maxime ALL=(ALL:ALL) ALL

# Sans mot de passe (très dangereux)
maxime ALL=(ALL) NOPASSWD: ALL

# Limité à des commandes spécifiques (sécurisé)
maxime ALL=(ALL) /usr/bin/apt, /usr/bin/systemctl

# Groupe sudo
%sudo ALL=(ALL:ALL) ALL
```

### Exploitation de sudo mal configuré

```bash
# Lister ses droits sudo
sudo -l

# Exemple de sortie dangereuse :
# (ALL) NOPASSWD: /usr/bin/find
# → Exploitable pour obtenir un shell root !
sudo find / -exec /bin/bash \; -quit

# Référence incontournable pour l'exploitation sudo
# https://gtfobins.github.io/#+sudo
```

### Surveillance sudo

```bash
# Chaque commande sudo est loggée
grep sudo /var/log/auth.log

# Exemple de log sudo
# Jan 15 10:23:45 server sudo: maxime : TTY=pts/0 ;
# PWD=/home/maxime ; USER=root ; COMMAND=/bin/bash
```

---

## 📊 Processus & Surveillance

### Voir les processus

```bash
# Vue instantanée
ps aux                    # Tous les processus
ps aux | grep nginx       # Filtrer par nom
ps -ef --forest           # Arborescence parent/enfant

# Vue dynamique
top                       # Classique
htop                      # Version améliorée (à installer)
btop                      # Version moderne

# Infos sur un processus précis
ps -p 1234 -o pid,ppid,user,cmd

# Processus consommant le plus de CPU
ps aux --sort=-%cpu | head -10

# Processus consommant le plus de RAM
ps aux --sort=-%mem | head -10
```

### Gestion des processus

```bash
# Arrêter un processus
kill 1234              # Signal SIGTERM (arrêt propre)
kill -9 1234           # Signal SIGKILL (arrêt forcé)
killall nginx          # Par nom
pkill -f "python3 app" # Par pattern

# Priorité des processus (nice)
nice -n 10 commande    # Lancer avec priorité basse
renice -n 5 -p 1234    # Changer la priorité d'un processus
```

### Surveillance des connexions réseau

```bash
# Connexions actives et ports ouverts
ss -tulnp              # Recommandé (remplace netstat)
netstat -tulnp         # Ancienne commande

# Explication des options :
# -t → TCP  -u → UDP  -l → Listen  -n → Numérique  -p → Processus

# Connexions établies uniquement
ss -tp

# Qui écoute sur le port 80 ?
ss -tulnp | grep :80

# Surveiller en temps réel
watch -n 1 ss -tulnp
```

### Analyse des fichiers ouverts

```bash
# Lister tous les fichiers ouverts par un processus
lsof -p 1234

# Quel processus utilise ce port ?
lsof -i :443
lsof -i :22

# Fichiers ouverts par un utilisateur
lsof -u maxime

# Connexions réseau seulement
lsof -i
```

---

## ⚙️ systemd & Services

### Qu'est-ce que systemd ?

`systemd` est le système d'initialisation (PID 1) des distributions Linux modernes. Il gère le démarrage du système, les services, les logs (journald) et bien plus.

```bash
# Structure d'un service systemd
# /etc/systemd/system/mon-service.service

[Unit]
Description=Mon service personnalisé
After=network.target

[Service]
Type=simple
User=www-data
ExecStart=/usr/bin/mon-programme
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Gestion des services

```bash
# État d'un service
systemctl status ssh
systemctl status nginx
systemctl status fail2ban

# Démarrer / Arrêter / Redémarrer
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl reload nginx    # Recharger config sans arrêt

# Activer au démarrage
systemctl enable nginx
systemctl disable nginx

# Voir tous les services
systemctl list-units --type=service
systemctl list-units --type=service --state=running
systemctl list-units --type=service --state=failed
```

### Services sensibles à surveiller

```bash
# Services qui NE devraient PAS tourner inutilement
systemctl status telnet    # ❌ Protocole non chiffré
systemctl status rsh       # ❌ Remote Shell non sécurisé
systemctl status ftp       # ❌ Transfert non chiffré
systemctl status avahi-daemon  # Souvent inutile

# Désactiver un service inutile
systemctl disable --now telnet

# Services de sécurité qui DEVRAIENT tourner
systemctl status ssh
systemctl status fail2ban
systemctl status ufw       # Ou iptables
systemctl status auditd    # Audit Linux
```

### journalctl — Logs systemd

```bash
# Tous les logs
journalctl

# Logs d'un service spécifique
journalctl -u ssh
journalctl -u nginx
journalctl -u fail2ban

# Logs en temps réel (follow)
journalctl -u ssh -f

# Logs depuis le dernier démarrage
journalctl -b

# Logs des dernières heures
journalctl --since "1 hour ago"
journalctl --since "2024-01-15 10:00" --until "2024-01-15 12:00"

# Niveau de priorité
journalctl -p err          # Erreurs uniquement
journalctl -p warning      # Avertissements et plus

# Format compact
journalctl -u nginx --no-pager | tail -50
```

---

## 🔑 SSH — Accès Distant Sécurisé

### Fonctionnement de SSH

SSH (Secure Shell) chiffre intégralement les communications. Il utilise un système de clés asymétriques.

```
Connexion SSH par mot de passe :
Client → [mot de passe chiffré] → Serveur SSH

Connexion SSH par clé :
Client possède : clé PRIVÉE (id_rsa)     → Reste sur le client
Serveur possède : clé PUBLIQUE (id_rsa.pub) → Dans ~/.ssh/authorized_keys
```

### Génération et gestion des clés

```bash
# Générer une paire de clés (ED25519 recommandé en 2024)
ssh-keygen -t ed25519 -C "maxime@monserveur"

# RSA avec longueur suffisante (alternative)
ssh-keygen -t rsa -b 4096 -C "maxime@monserveur"

# Localisation des clés
~/.ssh/id_ed25519      # Clé PRIVÉE → ne jamais partager !
~/.ssh/id_ed25519.pub  # Clé PUBLIQUE → à copier sur le serveur

# Copier la clé publique sur un serveur
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@192.168.1.10

# Permissions obligatoires
chmod 700 ~/.ssh/
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 600 ~/.ssh/authorized_keys
```

### Hardening SSH — /etc/ssh/sshd_config

```bash
# Éditer la configuration SSH du serveur
sudo nano /etc/ssh/sshd_config

# ===== CONFIGURATION SÉCURISÉE =====

# Changer le port par défaut (obscurity, pas une vraie sécurité)
Port 2222

# Désactiver la connexion root directe
PermitRootLogin no

# Désactiver l'authentification par mot de passe
PasswordAuthentication no
ChallengeResponseAuthentication no

# Autoriser uniquement les clés
PubkeyAuthentication yes

# Limiter les tentatives
MaxAuthTries 3
MaxSessions 5

# Timeout de connexion inactive
ClientAliveInterval 300
ClientAliveCountMax 2

# Autoriser uniquement certains utilisateurs
AllowUsers maxime admin

# Désactiver le forwarding X11 si inutile
X11Forwarding no

# Protocol SSH 2 uniquement
Protocol 2

# ===== Appliquer les changements =====
sudo systemctl restart sshd
```

### Commandes SSH avancées

```bash
# Connexion standard
ssh user@192.168.1.10
ssh -p 2222 user@192.168.1.10        # Port custom
ssh -i ~/.ssh/id_ed25519 user@host   # Clé spécifique

# Tunneling SSH (port forwarding)
# Local → Remote (accéder à un service distant)
ssh -L 8080:localhost:80 user@serveur
# → http://localhost:8080 accède au port 80 du serveur

# Dynamic (proxy SOCKS)
ssh -D 9050 user@serveur
# → Configurer le browser pour utiliser SOCKS5 localhost:9050

# Copie de fichiers
scp fichier.txt user@serveur:/home/user/
scp -r dossier/ user@serveur:/tmp/
rsync -avz -e ssh dossier/ user@serveur:/backup/

# SSH config pour simplifier (~/.ssh/config)
Host monserveur
    HostName 192.168.1.10
    User maxime
    Port 2222
    IdentityFile ~/.ssh/id_ed25519

# Utilisation simplifiée
ssh monserveur
```

### Détection d'attaques SSH

```bash
# Voir les tentatives de connexion échouées
grep "Failed password" /var/log/auth.log
grep "Invalid user" /var/log/auth.log

# Compter les tentatives par IP
grep "Failed password" /var/log/auth.log | \
  awk '{print $11}' | sort | uniq -c | sort -rn | head -20

# Connexions réussies
grep "Accepted" /var/log/auth.log

# Connexions root
grep "root" /var/log/auth.log | grep "Accepted"
```

---

## 📋 Logs Système

### Architecture des logs

```
/var/log/
├── auth.log        → Authentifications (SSH, sudo, PAM)
├── syslog          → Logs système généraux
├── kern.log        → Noyau Linux
├── dmesg           → Messages au démarrage
├── dpkg.log        → Paquets installés/supprimés
├── apache2/
│   ├── access.log  → Requêtes web
│   └── error.log   → Erreurs Apache
├── nginx/
│   ├── access.log
│   └── error.log
└── fail2ban.log    → Actions fail2ban
```

### Commandes d'analyse de logs

```bash
# Lecture basique
cat /var/log/auth.log
tail -f /var/log/auth.log       # Temps réel
tail -n 100 /var/log/syslog     # 100 dernières lignes
head -n 50 /var/log/kern.log    # 50 premières lignes

# Recherche dans les logs
grep "ERROR" /var/log/syslog
grep -i "fail" /var/log/auth.log         # Sans casse
grep -r "segfault" /var/log/             # Récursif
grep "192.168.1.100" /var/log/auth.log   # Par IP

# Analyse des logs Apache/Nginx
# Top 10 des IPs
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -10

# Requêtes avec erreurs 4xx/5xx
awk '$9 ~ /^[45]/' /var/log/nginx/access.log

# Requêtes par heure
awk '{print $4}' /var/log/nginx/access.log | cut -d: -f2 | sort | uniq -c

# Journaux compressés (archives)
zcat /var/log/auth.log.2.gz | grep "Failed"
zgrep "Failed" /var/log/auth.log*.gz
```

### Surveillance en temps réel

```bash
# Surveiller plusieurs logs simultanément
multitail /var/log/auth.log /var/log/syslog

# Alertes sur mots-clés
tail -f /var/log/auth.log | grep --line-buffered "Failed\|Invalid\|error"

# Avec journalctl
journalctl -f                              # Tous les logs
journalctl -f -u ssh -u nginx             # Plusieurs services
journalctl -f -p err                      # Erreurs uniquement
```

### Auditd — Audit avancé

```bash
# Installer auditd
sudo apt install auditd

# Configurer des règles d'audit
# Surveiller les accès à /etc/passwd
auditctl -w /etc/passwd -p rwa -k passwd_changes

# Surveiller les commandes sudo
auditctl -a always,exit -F arch=b64 -S execve -F euid=0 -k root_commands

# Lire les logs d'audit
ausearch -k passwd_changes
ausearch -k root_commands --start today
aureport --auth                 # Rapport d'authentification
aureport --failed               # Échecs uniquement
```

---

## 🔥 iptables & Pare-feu

### Concepts fondamentaux

iptables est le pare-feu natif Linux. Il fonctionne avec des **tables**, **chaînes** et **règles**.

```
TABLES principales :
├── filter    → Filtrage du trafic (INPUT, OUTPUT, FORWARD)
├── nat       → Traduction d'adresses
└── mangle    → Modification des paquets

CHAÎNES (filter) :
├── INPUT     → Paquets entrants vers le système
├── OUTPUT    → Paquets sortants du système
└── FORWARD   → Paquets traversant le système (routeur)

ACTIONS (targets) :
├── ACCEPT    → Laisser passer
├── DROP      → Bloquer silencieusement
└── REJECT    → Bloquer avec message d'erreur
```

### Commandes iptables essentielles

```bash
# Voir les règles actuelles
sudo iptables -L -v -n
sudo iptables -L -v -n --line-numbers    # Avec numéros de ligne

# Politique par défaut
sudo iptables -P INPUT DROP              # Bloquer tout par défaut (entrant)
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT           # Autoriser tout (sortant)

# Autoriser les connexions établies
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Autoriser loopback
sudo iptables -A INPUT -i lo -j ACCEPT

# Autoriser SSH (port 22)
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Autoriser HTTP et HTTPS
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Bloquer une IP spécifique
sudo iptables -A INPUT -s 192.168.1.100 -j DROP

# Limiter les connexions SSH (anti-brute-force)
sudo iptables -A INPUT -p tcp --dport 22 -m limit --limit 3/min --limit-burst 5 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 22 -j DROP

# Bloquer le scan de ports (protection basique)
sudo iptables -A INPUT -p tcp --tcp-flags ALL NONE -j DROP    # Null scan
sudo iptables -A INPUT -p tcp --tcp-flags ALL ALL -j DROP     # XMAS scan

# Supprimer une règle (par numéro de ligne)
sudo iptables -D INPUT 3

# Vider toutes les règles
sudo iptables -F
```

### Sauvegarder et restaurer

```bash
# Sauvegarder les règles
sudo iptables-save > /etc/iptables/rules.v4

# Restaurer les règles
sudo iptables-restore < /etc/iptables/rules.v4

# Persistance automatique
sudo apt install iptables-persistent
sudo netfilter-persistent save
```

### UFW — Interface simplifiée pour iptables

```bash
# UFW est plus simple qu'iptables direct
sudo apt install ufw

# Activer UFW
sudo ufw enable

# Politique par défaut
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Autoriser des services
sudo ufw allow ssh
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 2222/tcp         # SSH sur port custom

# Autoriser une IP spécifique
sudo ufw allow from 192.168.1.0/24

# Bloquer une IP
sudo ufw deny from 10.0.0.50

# Voir les règles
sudo ufw status verbose
sudo ufw status numbered

# Supprimer une règle
sudo ufw delete 3
sudo ufw delete allow 80/tcp

# Désactiver
sudo ufw disable
```

---

## 🛡️ fail2ban — Protection contre le Brute-Force

### Qu'est-ce que fail2ban ?

`fail2ban` surveille les logs système et bloque automatiquement les IPs qui effectuent trop de tentatives d'authentification échouées.

```
Mécanisme :
Log auth.log → Détection tentatives → Seuil atteint → Ban IP via iptables
```

### Installation et configuration

```bash
# Installation
sudo apt install fail2ban

# Démarrer et activer
sudo systemctl enable --now fail2ban

# Fichier de config principal
# NE PAS modifier jail.conf directement
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
```

### Configuration de jail.local

```ini
[DEFAULT]
# Temps de ban (en secondes)
bantime  = 3600         # 1 heure
# Fenêtre de temps pour compter les tentatives
findtime = 600          # 10 minutes
# Nombre de tentatives avant ban
maxretry = 5

# IP à ne jamais bannir (ton IP de gestion !)
ignoreip = 127.0.0.1/8 192.168.1.0/24

# Notification email (optionnel)
destemail = ton@email.com
sendername = Fail2Ban
mta = sendmail

# Action par défaut
action = %(action_mwl)s   # Ban + email + log

# ===== JAIL SSH =====
[sshd]
enabled  = true
port     = ssh            # ou 2222 si port custom
filter   = sshd
logpath  = /var/log/auth.log
maxretry = 3              # Plus strict que le défaut
bantime  = 86400          # 24h pour SSH

# ===== JAIL APACHE =====
[apache-auth]
enabled  = true
port     = http,https
filter   = apache-auth
logpath  = /var/log/apache2/error.log
maxretry = 6

# ===== JAIL NGINX =====
[nginx-http-auth]
enabled  = true
port     = http,https
filter   = nginx-http-auth
logpath  = /var/log/nginx/error.log
maxretry = 6
```

### Commandes fail2ban

```bash
# Status général
sudo fail2ban-client status

# Status d'une jail spécifique
sudo fail2ban-client status sshd

# Voir les IPs bannies
sudo fail2ban-client status sshd | grep "Banned IP"

# Débannir une IP manuellement
sudo fail2ban-client set sshd unbanip 192.168.1.100

# Bannir manuellement une IP
sudo fail2ban-client set sshd banip 10.0.0.50

# Recharger la configuration
sudo fail2ban-client reload

# Logs fail2ban
tail -f /var/log/fail2ban.log
grep "Ban " /var/log/fail2ban.log | tail -20
```

### Créer un filtre personnalisé

```bash
# Exemple : bloquer les scans web
sudo nano /etc/fail2ban/filter.d/nginx-scan.conf
```
```ini
[Definition]
failregex = ^<HOST> .* "(GET|POST) .*\.(php|asp|aspx|jsp).*" (404|403)
ignoreregex =
```
```bash
# Jail associée dans jail.local
[nginx-scan]
enabled  = true
port     = http,https
filter   = nginx-scan
logpath  = /var/log/nginx/access.log
maxretry = 10
bantime  = 3600
```

---

## 💻 Commandes Essentielles Cyber

### Reconnaissance système

```bash
# Infos système
uname -a                          # Kernel et architecture
cat /etc/os-release               # Distribution Linux
hostname -f                       # Nom d'hôte
id                                # Utilisateur et groupes courants
whoami                            # Utilisateur courant
w                                 # Utilisateurs connectés

# Informations réseau
ip addr show                      # Interfaces réseau
ip route show                     # Table de routage
cat /etc/resolv.conf              # DNS configurés
cat /etc/hosts                    # Hosts locaux
arp -a                            # Table ARP

# Utilisateurs et groupes
cat /etc/passwd                   # Comptes utilisateurs
cat /etc/group                    # Groupes
cat /etc/shadow                   # Hashs mots de passe (root only)
lastlog                           # Dernières connexions
last                              # Historique des connexions
who                               # Connectés actuellement
```

### Recherche de fichiers sensibles

```bash
# Fichiers avec SUID/SGID
find / -perm -4000 2>/dev/null    # SUID
find / -perm -2000 2>/dev/null    # SGID

# Fichiers modifiés récemment
find / -mtime -1 2>/dev/null      # Dernières 24h
find /etc -mtime -7 2>/dev/null   # /etc modifié cette semaine

# Fichiers appartenant à root et écriture monde
find / -user root -perm -o+w 2>/dev/null

# Fichiers sans propriétaire (signe de compromission)
find / -nouser -o -nogroup 2>/dev/null

# Recherche de mots de passe dans les fichiers
grep -r "password" /etc/ 2>/dev/null
grep -r "passwd" /var/www/ 2>/dev/null
grep -r "API_KEY\|SECRET\|TOKEN" /home/ 2>/dev/null

# Fichiers cachés
find /home -name ".*" -type f 2>/dev/null
```

### Analyse réseau

```bash
# Ports ouverts (local)
ss -tulnp
netstat -tulnp

# Scan réseau rapide (nmap)
nmap -sV 192.168.1.0/24           # Découverte réseau
nmap -sV -sC 192.168.1.10         # Scan complet avec scripts
nmap -p- 192.168.1.10             # Tous les ports

# Capture de trafic (tcpdump)
tcpdump -i eth0                   # Tout le trafic
tcpdump -i eth0 port 80           # Trafic HTTP
tcpdump -i eth0 host 192.168.1.10 # Trafic d'une IP
tcpdump -i eth0 -w capture.pcap   # Sauvegarder

# Traceroute
traceroute 8.8.8.8
mtr 8.8.8.8                       # Version temps réel
```

### Analyse de fichiers suspects

```bash
# Type de fichier (ignore l'extension)
file suspicious_file

# Chaînes de caractères dans un binaire
strings malware.bin | less
strings malware.bin | grep -E "http|192\.|password|cmd"

# Hash d'un fichier (vérification d'intégrité)
md5sum fichier.bin
sha256sum fichier.bin

# Comparer avec VirusTotal
# sha256sum malware.bin → coller le hash sur virustotal.com

# Voir les processus lancés par un utilisateur
ps aux | grep username

# Historique des commandes
cat ~/.bash_history
cat ~/.zsh_history
```

### Crontab — Persistance suspecte

```bash
# Voir les crons de l'utilisateur courant
crontab -l

# Voir les crons de tous les utilisateurs
for user in $(cut -f1 -d: /etc/passwd); do
  echo "=== $user ===" && crontab -u $user -l 2>/dev/null
done

# Crons système
ls -la /etc/cron.*
cat /etc/crontab
ls -la /var/spool/cron/
```

---

## ⚠️ Erreurs de Sécurité Fréquentes

### 1. Se connecter en root directement via SSH

```bash
# ❌ MAUVAIS dans /etc/ssh/sshd_config
PermitRootLogin yes

# ✅ BON
PermitRootLogin no
# Se connecter en user normal, puis sudo si nécessaire
```

### 2. Mot de passe SSH activé

```bash
# ❌ MAUVAIS
PasswordAuthentication yes

# ✅ BON — clés SSH uniquement
PasswordAuthentication no
PubkeyAuthentication yes
```

### 3. Permissions 777 sur des fichiers/répertoires

```bash
# ❌ MAUVAIS (tout le monde peut lire, écrire, exécuter)
chmod 777 /var/www/html/uploads/
chmod 777 config.php

# ✅ BON
chmod 755 /var/www/html/uploads/    # Répertoire web
chmod 644 config.php                # Fichier de config
chmod 600 secrets.env               # Fichier avec secrets
```

### 4. Clés SSH ou mots de passe dans le code

```bash
# ❌ MAUVAIS (dans un script ou fichier config)
DB_PASSWORD="motdepasse123"
AWS_SECRET="wJalrXUtnFEMI/K7MDENG"

# ✅ BON — Variables d'environnement ou secrets manager
DB_PASSWORD=$(cat /run/secrets/db_password)
# Ou via un .env non commité avec .gitignore
```

### 5. Pas de pare-feu configuré

```bash
# Vérifier l'état du pare-feu
sudo ufw status
sudo iptables -L

# ❌ Résultat courant sur serveur fraîchement installé :
# Status: inactive
# → Tous les ports sont accessibles !

# ✅ Activer immédiatement
sudo ufw default deny incoming
sudo ufw allow ssh
sudo ufw enable
```

### 6. Services inutiles qui tournent

```bash
# Lister les services actifs
systemctl list-units --type=service --state=running

# Services à désactiver s'ils sont inutiles :
sudo systemctl disable --now telnet
sudo systemctl disable --now rlogin
sudo systemctl disable --now cups     # Impression
sudo systemctl disable --now bluetooth
sudo systemctl disable --now avahi-daemon
```

### 7. Packages non mis à jour

```bash
# ❌ Système jamais mis à jour = CVE exploitables

# ✅ Vérifier les mises à jour de sécurité
sudo apt update
sudo apt list --upgradable 2>/dev/null | grep -i security

# Appliquer les mises à jour de sécurité uniquement
sudo apt upgrade -y

# Automatiser les mises à jour de sécurité
sudo apt install unattended-upgrades
sudo dpkg-reconfigure unattended-upgrades
```

### 8. umask trop permissif

```bash
# ❌ MAUVAIS (défaut sur certains systèmes)
umask 000    # Nouveaux fichiers en 666, répertoires en 777

# ✅ BON
umask 022    # Fichiers en 644, répertoires en 755
umask 027    # Plus restrictif (fichiers en 640)
```

### 9. Comptes utilisateurs avec shell inutile

```bash
# Vérifier les comptes avec un shell
grep -v "nologin\|false" /etc/passwd

# Les comptes de service ne devraient pas avoir de shell
# ❌ MAUVAIS
www-data:x:33:33:www-data:/var/www:/bin/bash

# ✅ BON
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin

# Corriger
sudo usermod -s /usr/sbin/nologin www-data
```

### 10. Logs non surveillés

```bash
# ❌ Ne jamais regarder les logs = attaque indétectable

# ✅ Surveiller activement
# Installer logwatch pour des rapports quotidiens
sudo apt install logwatch
sudo logwatch --detail High --mailto ton@email.com --range today

# Ou simplement vérifier régulièrement
grep "Failed\|Invalid\|error" /var/log/auth.log | tail -50
```

---

## 🧪 Labs & Exercices Pratiques

### Lab 1 — Audit des permissions SUID

```bash
# 1. Lister tous les binaires SUID
find / -perm -4000 -type f 2>/dev/null > suid_binaires.txt
cat suid_binaires.txt

# 2. Pour chaque binaire, vérifier sur GTFOBins
# https://gtfobins.github.io/

# 3. Comparer avec une liste saine
# Les SUID légitimes sur Ubuntu :
/usr/bin/passwd
/usr/bin/sudo
/usr/bin/su
/usr/bin/newgrp
# Tout autre SUID inhabituel mérite investigation
```

### Lab 2 — Hardening SSH complet

```bash
# 1. Sauvegarder la config actuelle
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak

# 2. Générer une paire de clés ED25519
ssh-keygen -t ed25519 -C "lab-ssh"

# 3. Configurer sshd_config selon ce guide
sudo nano /etc/ssh/sshd_config

# 4. Tester la config sans redémarrer
sudo sshd -t

# 5. Redémarrer SSH
sudo systemctl restart sshd

# 6. Tester la connexion (depuis un autre terminal !)
ssh -i ~/.ssh/id_ed25519 user@localhost
```

### Lab 3 — Mise en place fail2ban + analyse des logs

```bash
# 1. Installer et configurer fail2ban
sudo apt install fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local

# 2. Activer la jail SSH avec paramètres stricts
sudo nano /etc/fail2ban/jail.local
# maxretry = 3, bantime = 3600

# 3. Simuler des tentatives de connexion échouées
# (depuis une autre IP de test)
for i in {1..5}; do ssh wronguser@localhost; done

# 4. Vérifier le ban
sudo fail2ban-client status sshd

# 5. Analyser les logs
tail -f /var/log/fail2ban.log
```

### Plateformes d'entraînement

| Plateforme | Description | Lien |
|------------|-------------|------|
| **OverTheWire Bandit** | Wargame Linux pour débutants | [overthewire.org](https://overthewire.org/wargames/bandit/) |
| **TryHackMe Linux** | Parcours guidés | [tryhackme.com](https://tryhackme.com) |
| **HackTheBox** | Labs Linux réalistes | [hackthebox.com](https://hackthebox.com) |
| **Linux Journey** | Apprentissage interactif | [linuxjourney.com](https://linuxjourney.com) |
| **VulnHub** | VMs vulnérables Linux | [vulnhub.com](https://vulnhub.com) |

---

## 📚 Ressources

### Documentation officielle
- 📖 [Linux man pages](https://man7.org/linux/man-pages/)
- 📖 [Arch Wiki](https://wiki.archlinux.org/) — La meilleure doc Linux (toutes distros)
- 📖 [Ubuntu Security Guide](https://ubuntu.com/security/certifications/docs/usg)

### Références cybersécurité
- 🔧 [GTFOBins](https://gtfobins.github.io/) — Binaires Linux exploitables (SUID, sudo)
- 🔧 [ExplainShell](https://explainshell.com/) — Décortiquer une commande
- 🔧 [SS64 Linux](https://ss64.com/bash/) — Référence commandes bash
- 🔧 [LinPEAS](https://github.com/carlospolop/PEASS-ng) — Enumération Linux (pentest)

### Cheat sheets
- 📋 [Linux Command Cheatsheet](https://cheatography.com/davechild/cheat-sheets/linux-command-line/)
- 📋 [iptables Cheatsheet](https://gist.github.com/mcastelino/c38e71eb0809d1427a6650d843c42ac2)
- 📋 [SSH Cheatsheet](https://gist.github.com/bradtraversy/f407d642bdc3b31681bc7e56d95485b6)

---

## 📖 Lexique

| Terme | Définition |
|-------|-----------|
| **SUID** | Set User ID — exécuter un fichier avec les droits de son propriétaire |
| **SGID** | Set Group ID — exécuter avec les droits du groupe propriétaire |
| **Sticky bit** | Seul le propriétaire peut supprimer ses fichiers dans le répertoire |
| **umask** | Masque de permissions retiré à la création de fichiers |
| **sudo** | Exécuter une commande avec les privilèges d'un autre utilisateur |
| **sudoers** | Fichier de configuration des droits sudo |
| **systemd** | Système d'init Linux gérant les services et les logs |
| **journald** | Daemon de logs de systemd |
| **PAM** | Pluggable Authentication Modules — couche d'authentification Linux |
| **SSH** | Secure Shell — protocole d'accès distant chiffré |
| **iptables** | Pare-feu intégré au noyau Linux |
| **UFW** | Uncomplicated Firewall — interface simplifiée pour iptables |
| **fail2ban** | Outil de protection automatique contre le brute-force |
| **auditd** | Daemon d'audit Linux pour la journalisation avancée |
| **PID** | Process ID — identifiant unique d'un processus |
| **crontab** | Planificateur de tâches Linux |
| **lsof** | List Open Files — liste les fichiers ouverts par les processus |

---

## ⚠️ Disclaimer

> Ce guide est **strictement éducatif**. Les techniques et outils présentés doivent être utilisés uniquement sur des systèmes dont tu as l'autorisation explicite.
>
> Toute utilisation non autorisée est illégale et contraire à l'éthique.

---

## 🤝 Contribution

Les contributions sont les bienvenues !

1. Fork le projet
2. Crée ta branche (`git checkout -b feature/ajout-contenu`)
3. Commit (`git commit -m 'Ajout : hardening Apache'`)
4. Push (`git push origin feature/ajout-contenu`)
5. Ouvre une Pull Request

---

<div align="center">

**⭐ Si ce guide t'a été utile, laisse une étoile !**

[![GitHub](https://img.shields.io/badge/GitHub-Maxime288-181717?style=for-the-badge&logo=github)](https://github.com/Maxime288)

*Made with ❤️ for the cybersecurity community*

</div>

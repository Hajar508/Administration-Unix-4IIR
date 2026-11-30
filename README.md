# TP5-Integration-Reseaux-Linux
# TP 5 : Intégration dans les réseaux sous Linux

**Module :** Administration Unix, 4IIR, EMSI
**Professeur :** M.Noreddine Abghour
**Étudiante :** Hajar Mahraja
**Année :** 2026/2027
**Environnement :** Red Hat Enterprise Linux 9.8 (VMware Workstation)

## Objectif
Explorer les commandes de configuration et de gestion des interfaces réseau sous Linux : la commande classique `ip`, puis les outils modernes de NetworkManager, `nmcli` et `nmtui`, et enfin les fichiers de configuration réseau du système.

## Structure du dépôt
```
├── README.md      # compte rendu
├── captures/      # captures d'écran numérotées
└── configs/       # profils NetworkManager (ens160, ens160-static, ens160-dhcp)
```

## Préparation : identification de l'interface réseau
La machine virtuelle est connectée en mode **NAT** de VMware. Son interface réseau s'appelle **`ens160`** et le profil NetworkManager associé porte le même nom, `ens160`. Toutes les commandes ont été exécutées en `root`.

| Élément | Valeur |
|---|---|
| Interface | `ens160` (nom alternatif `enp3s0`) |
| Adresse MAC | `00:0c:29:6e:62:fd` |
| Adresse IP (DHCP) | `192.168.109.130/24` |
| Passerelle | `192.168.109.2` |
| Profil NetworkManager | `ens160` |

---

## Atelier 1 : exploration de la commande ip

### Q1. Lister les interfaces réseau
```bash
ip addr show
ip a
```
![ip a](captures/01-ip-a.png)

`ip a` est le raccourci de `ip addr show` (outil **iproute2**, qui remplace `ifconfig`). On voit deux interfaces : `lo` (boucle locale, `127.0.0.1/8`) et **`ens160`**, à l'état `UP`, avec l'adresse `192.168.109.130/24`. Le mot `dynamic` indique que cette adresse a été obtenue par DHCP.

### Q2. Désactiver l'interface
```bash
ip link set ens160 down
ip a
```
![interface désactivée](captures/02-interface-down.png)

L'interface passe à l'état **`DOWN`** et le drapeau `UP` disparaît. La machine n'a plus d'accès au réseau.

### Q3. Activer l'interface
```bash
ip link set ens160 up
ip a
```
![interface activée](captures/03-interface-up.png)

L'interface repasse à l'état **`UP`**, et NetworkManager lui réapplique automatiquement son adresse IP.

### Q4. Ajouter une adresse IP temporaire
```bash
ip addr add 192.168.1.200/24 dev ens160
ip a
```
![ajout d'une adresse](captures/04-ip-addr-add.png)

`ens160` possède maintenant **deux adresses IPv4** : `192.168.109.130/24` et `192.168.1.200/24`. L'ancienne adresse n'est pas supprimée, car une carte peut porter plusieurs adresses.

### Q5 et Q6. Supprimer l'adresse ajoutée
```bash
ip addr del 192.168.1.200/24 dev ens160
ip a
```
![suppression de l'adresse](captures/05-ip-addr-del.png)

Seule l'adresse d'origine `192.168.109.130/24` reste sur l'interface.

### Q7 et Q8. Passerelle par défaut et table de routage
Comme le demande l'énoncé, la passerelle est l'adresse IP de ma propre interface.
```bash
ip route add default via 192.168.109.130
ip route show
```
![table de routage](captures/06-ip-route.png)

```
default via 192.168.109.130 dev ens160
default via 192.168.109.2 dev ens160 proto dhcp src 192.168.109.130 metric 100
192.168.109.0/24 dev ens160 proto kernel scope link src 192.168.109.130 metric 100
```

La table contient deux routes par défaut :
- **`192.168.109.2`** : la vraie passerelle (le routeur NAT de VMware), ajoutée par NetworkManager avec une métrique de **100** ;
- **`192.168.109.130`** : la route que j'ai ajoutée. Sans métrique précisée, elle vaut **0** ; elle est donc prioritaire.

J'ai ensuite supprimé la route ajoutée pour retrouver l'accès à Internet : `ip route del default via 192.168.109.130`.

Toutes les modifications faites avec `ip` sont **temporaires** : elles agissent directement sur le noyau et disparaissent au redémarrage.

---

## Atelier 2 : exploration de l'outil nmcli

Avec `nmcli`, il faut distinguer deux notions :
- un **périphérique** (device) est la carte réseau elle-même (`ens160`, `lo`) ;
- une **connexion** (profil) est une configuration enregistrée sur disque (adresse IP, passerelle, DNS, méthode). Une même carte peut avoir plusieurs profils, mais un seul est actif à la fois.

### Q1. Lister les périphériques réseau
```bash
nmcli device status
```
![nmcli device status](captures/07-device-status.png)

`ens160` est de type `ethernet`, à l'état `connected`, et utilise la connexion `ens160`.

### Q2. Déconnecter l'interface
```bash
nmcli device disconnect ens160
```
![déconnexion](captures/08-device-disconnect.png)

L'interface passe à l'état `disconnected` : la machine perd l'accès au réseau.

### Q3. Reconnecter l'interface
```bash
nmcli device connect ens160
```
![reconnexion](captures/09-device-connect.png)

Le message `successfully activated` s'affiche : l'interface récupère son adresse et l'accès au réseau est rétabli.

### Q4. Lister les connexions (profils)
```bash
nmcli connection show
```
![nmcli connection show](captures/10-connection-show.png)

Le profil actif sur la carte s'appelle **`ens160`**. C'est ce nom que j'utilise dans toutes les questions suivantes.

### Q5 et Q6. Configurer une adresse IP statique
```bash
nmcli connection modify ens160 ipv4.addresses 192.168.1.100/24 ipv4.gateway 192.168.1.1 ipv4.dns 8.8.8.8 ipv4.method manual
nmcli connection show ens160 | grep ipv4
```
![profil statique](captures/11-profil-statique.png)

Le profil contient bien `ipv4.method: manual`, l'adresse `192.168.1.100/24`, la passerelle `192.168.1.1` et le DNS `8.8.8.8`. Cependant, `nmcli connection modify` **enregistre** le profil sans l'**appliquer** : l'interface garde son ancienne adresse tant que la connexion n'est pas réactivée.

### Q7 et Q8. Désactiver puis réactiver la connexion
```bash
nmcli connection down ens160
nmcli connection up ens160
ip a
```
![adresse statique appliquée](captures/12-ip-statique.png)

Après `connection up`, `ens160` porte l'adresse **`192.168.1.100/24`** : la configuration statique est appliquée. Cette adresse n'appartient pas au réseau NAT de VMware (`192.168.109.0/24`), donc la machine n'a plus accès à Internet.

### Q9 et Q10. Revenir en DHCP
```bash
nmcli connection modify ens160 ipv4.method auto
nmcli connection show ens160 | grep ipv4
```
![retour en DHCP](captures/13-profil-dhcp.png)

La méthode passe à `auto`, mais l'adresse, la passerelle et le DNS statiques **restent enregistrés** dans le profil : changer la méthode ne les efface pas.

### Q11 et Note. Relancer NetworkManager et supprimer l'adresse en trop
En mode `auto`, NetworkManager ajoute l'adresse statique restée dans le profil **en plus** de l'adresse DHCP. Pour la supprimer, j'ai appliqué la Note de l'énoncé :
```bash
nmcli connection modify ens160 ipv4.gateway ""
nmcli connection modify ens160 -ipv4.addresses 192.168.1.100/24
nmcli networking off
nmcli networking on
ping -c 2 8.8.8.8
```
![networking on](captures/14-networking-on.png)

- `ipv4.gateway ""` vide la passerelle statique.
- Le signe **`-`** devant `ipv4.addresses` retire l'adresse de la liste au lieu de la remplacer.
- `networking off` puis `on` réapplique le profil.

Le `ping` répond (`0% packet loss`) : la machine utilise de nouveau sa seule adresse DHCP, `192.168.109.130`.

### Application : deux profils pour une même carte réseau

**A et B. Création d'un profil statique et d'un profil DHCP**
```bash
nmcli connection add type ethernet con-name "ens160-static" ifname ens160 ipv4.addresses 192.168.1.100/24 ipv4.gateway 192.168.1.1 ipv4.dns "8.8.8.8,1.1.1.1" ipv4.method manual
nmcli connection add type ethernet con-name "ens160-dhcp" ifname ens160 ipv4.method auto
```

**C. Vérification des profils**
```bash
nmcli connection show
```
![deux profils créés](captures/15-deux-profils.png)

La carte `ens160` dispose maintenant de trois profils : `ens160`, `ens160-static` et `ens160-dhcp`.

**D. Activation du profil statique**
```bash
nmcli connection up ens160-static
ip a
```
![profil statique actif](captures/16-profil-static-actif.png)

L'interface prend l'adresse `192.168.1.100/24`.

**D. Activation du profil DHCP**
```bash
nmcli connection up ens160-dhcp
ip a
```
![profil DHCP actif](captures/17-profil-dhcp-actif.png)

L'interface récupère l'adresse `192.168.109.130/24` donnée par le serveur DHCP de VMware, et l'accès à Internet revient.

**Un seul profil peut être actif à la fois sur une carte** : activer un profil désactive automatiquement le précédent. On peut ainsi basculer en une seule commande entre le réseau local (statique) et Internet (DHCP).

### Alternative : l'outil interactif nmtui
```bash
nmtui
```
![menu nmtui](captures/18-nmtui-menu.png)

`nmtui` propose trois options : **Edit a connection**, **Activate a connection** et **Set system hostname**.

Dans *Edit a connection*, j'ai ouvert le profil `ens160-dhcp`. Il est associé à `ens160 (00:0C:29:6E:62:FD)`, et ses configurations IPv4 et IPv6 sont en `Automatic`. J'ai ajouté le serveur DNS `1.1.1.1`, puis validé avec `<OK>`.

![édition du profil dans nmtui](captures/19-nmtui-profil.png)

Vérification avec `nmcli` :
```bash
nmcli connection show ens160-dhcp | grep ipv4.dns
```
```
ipv4.dns:            1.1.1.1
```

La modification faite dans `nmtui` apparaît bien dans `nmcli` : les deux outils modifient les **mêmes profils** NetworkManager.

---

## Atelier 3 : exploration des fichiers de configuration réseau

### 1. Fichier /etc/resolv.conf
```bash
cat /etc/resolv.conf
```
![resolv.conf](captures/20-resolv-conf.png)

Ce fichier contient les **serveurs DNS** (lignes `nameserver`). Sa première ligne, `# Generated by NetworkManager`, indique qu'il est **généré automatiquement** : une modification manuelle serait écrasée. Il faut plutôt configurer le DNS dans le profil, avec `ipv4.dns`.

### 2. Répertoire /etc/NetworkManager/system-connections/
```bash
ls /etc/NetworkManager/system-connections/
cat /etc/NetworkManager/system-connections/ens160-static.nmconnection
```
![profils NetworkManager](captures/21-profils-nm.png)

Chaque profil correspond à un fichier `.nmconnection` : `ens160.nmconnection`, `ens160-static.nmconnection` et `ens160-dhcp.nmconnection`.

```ini
[connection]
id=ens160-static
uuid=2cb0b183-a7aa-4e0f-8a75-378fcce740a7
type=ethernet
interface-name=ens160

[ethernet]

[ipv4]
address1=192.168.1.100/24
dns=8.8.8.8;1.1.1.1;
gateway=192.168.1.1
method=manual

[ipv6]
addr-gen-mode=default
method=auto

[proxy]
```

| Section | Contenu |
|---|---|
| `[connection]` | nom du profil (`id`), identifiant unique (`uuid`), type, interface |
| `[ipv4]` | adresse, DNS, passerelle, méthode (`manual` = statique, `auto` = DHCP) |
| `[ipv6]` | même chose pour IPv6 |

On retrouve exactement les valeurs passées à `nmcli connection add` : `nmcli` ne fait qu'écrire ces fichiers.

Fichiers : [`configs/ens160.nmconnection`](configs/ens160.nmconnection), [`configs/ens160-static.nmconnection`](configs/ens160-static.nmconnection), [`configs/ens160-dhcp.nmconnection`](configs/ens160-dhcp.nmconnection)

Après une modification manuelle de ces fichiers, il faut redémarrer NetworkManager :
```bash
systemctl restart NetworkManager
```
![redémarrage de NetworkManager](captures/22-restart-nm.png)

La commande ne renvoie aucun message, ce qui signifie que le service a redémarré correctement.

### 3. Configuration du nom d'hôte
**Modification temporaire**
```bash
hostname
hostname tp5-temp
systemctl restart systemd-hostnamed
```
![nom d'hôte temporaire](captures/23-hostname-temporaire.png)

`hostname` change le nom **jusqu'au prochain redémarrage** : le fichier `/etc/hostname` n'est pas modifié.

**Modification permanente**
```bash
hostnamectl set-hostname tp5-4iir
cat /etc/hostname
```
![nom d'hôte permanent](captures/24-hostnamectl.png)

`hostnamectl` change le nom **de façon permanente** : il est écrit dans `/etc/hostname`.

### 4. Fichier /etc/hosts
```bash
cat /etc/hosts
echo "192.168.1.200   serveur-test.local" >> /etc/hosts
cat /etc/hosts
ping -c 4 serveur-test.local
```
![fichier hosts](captures/25-etc-hosts.png)

Ce fichier associe des noms d'hôtes à des adresses IP. Il est consulté **avant** le DNS. Le `ping` affiche `PING serveur-test.local (192.168.1.200)` : le nom est bien traduit en adresse IP. Il n'y a pas de réponse, car aucune machine n'utilise cette adresse ; seule la **résolution du nom** est testée ici.

---

## Remarques
- La VM est en mode NAT de VMware, sur le réseau `192.168.109.0/24`. Les adresses statiques de l'énoncé (`192.168.1.x`) n'appartiennent pas à ce réseau : avec ces adresses, la machine perd l'accès à Internet, ce qui est normal.
- Le nom générique du profil dans l'énoncé (`<nom_connexion>`) a été remplacé par le vrai nom du profil, `ens160`.
- La ligne de `/etc/hosts` a été ajoutée avec `echo ... >>` au lieu de `nano`.
- Les fichiers ont été transférés de la VM vers Windows avec `scp`, puis publiés avec Git for Windows.

## Conclusion
Ce TP m'a permis de configurer les interfaces réseau de deux façons. La commande `ip` agit directement sur le noyau, mais ses modifications sont temporaires. `nmcli` et `nmtui` gèrent des **profils** permanents, enregistrés dans `/etc/NetworkManager/system-connections/` ; un profil n'est appliqué qu'au moment où on l'active, et une même carte peut avoir plusieurs profils (statique et DHCP). J'ai aussi exploré les fichiers `/etc/resolv.conf` (DNS), `/etc/hostname` (nom d'hôte) et `/etc/hosts` (résolution locale des noms).

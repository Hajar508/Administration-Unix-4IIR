# TP4-Administration-Unix-Paquetages
# TP 4 : Gestion des paquetages sous Linux

**Module :** Administration Unix, 4IIR, EMSI
**Professeur :** M.Noreddine Abghour
**Étudiante :** Hajar Mahraja
**Année :** 2026/2027
**Environnement :** Red Hat Enterprise Linux 9.8 (VMware Workstation)

## Objectif
Maîtriser la gestion des paquetages sous Linux avec `rpm`, avec `dnf`, et en créant un dépôt de logiciels local.

## Structure du dépôt
```
├── README.md      # compte rendu
├── captures/      # captures d'écran numérotées
├── configs/       # fichiers de dépôt (local.repo, mon_depot.repo)
└── sorties/       # sorties de commandes enregistrées
```

## Préparation : dépôt local depuis le DVD de RHEL 9
La machine virtuelle n'est pas enregistrée auprès de Red Hat : aucun dépôt officiel n'est disponible. J'ai donc utilisé le **DVD d'installation de RHEL 9** comme dépôt local, monté sur `/mnt/cdrom`. Le fichier `/etc/yum.repos.d/local.repo` définit deux dépôts, `local-baseos` et `local-appstream`.

```bash
mkdir -p /mnt/cdrom
mount /dev/sr0 /mnt/cdrom
dnf clean all
dnf repolist
```
![repolist initial](captures/00-repolist-initial.png)

Le DVD fournit les mêmes paquetages que les dépôts officiels, mais **aucune mise à jour**. L'énoncé parle de RHEL 8 (`rhel-8-for-x86_64-appstream-rpms`) : j'ai adapté les noms à RHEL 9, et le dépôt `local-appstream` joue le rôle du dépôt AppStream.

Fichier : [`configs/local.repo`](configs/local.repo)

---

## Atelier 1 : gestion de paquetages avec rpm

### Q1. Liste des paquetages installés et leur nombre
```bash
rpm -qa | head -20
rpm -qa | wc -l
```
![rpm -qa](captures/01-rpm-qa-count.png)

`rpm -qa` liste tous les paquetages installés, `wc -l` compte les lignes. Le système contient ** 1200 paquetages**.

### Q2. Le paquetage binutils est-il installé ?
```bash
rpm -q binutils
rpm -qi binutils
```
![rpm -qi binutils](captures/02-rpm-qi-binutils.png)

`-q` interroge la base RPM, `-i` affiche les informations du paquetage (nom, version, taille, licence, résumé).

### Q3. Fichiers du paquetage binutils
```bash
rpm -ql binutils
```
![rpm -ql binutils](captures/03-rpm-ql-binutils.png)

`-l` liste les fichiers installés par le paquetage.

### Q4. Paquetage d'origine du fichier /etc/services
```bash
rpm -qf /etc/services
```
![rpm -qf /etc/services](captures/04-rpm-qf-services.png)

`-f` donne le paquetage propriétaire d'un fichier : `/etc/services` provient du paquetage **`setup`**.

### Q5. Fichiers modifiés de nfs-utils et pam
```bash
rpm -q nfs-utils pam
rpm -V nfs-utils pam
```
![rpm -V nfs-utils pam](captures/05-rpm-V-nfs-pam.png)

`-V` compare l'état actuel des fichiers à celui enregistré dans la base RPM. `nfs-utils` n'étant pas installé au départ, je l'ai installé pour l'exercice.

- **`nfs-utils`** : aucune ligne, donc aucun fichier modifié depuis l'installation.
- **`pam`** : cinq fichiers de configuration sont signalés.

```
....L....  c /etc/pam.d/fingerprint-auth
....L....  c /etc/pam.d/password-auth
....L....  c /etc/pam.d/postlogin
....L....  c /etc/pam.d/smartcard-auth
....L....  c /etc/pam.d/system-auth
```

| Code | Signification |
|---|---|
| `S` | taille modifiée |
| `5` | somme de contrôle (contenu) modifiée |
| `T` | date de modification différente |
| `M` | permissions modifiées |
| `U` / `G` | propriétaire / groupe modifié |
| `L` | lien symbolique différent |
| `c` | fichier de configuration |

Le code `L` indique que ces fichiers sont désormais des **liens symboliques**. Sur RHEL 9, l'outil `authselect` remplace ces fichiers par des liens vers `/etc/authselect/` : cette différence avec le paquetage d'origine est **normale**. Les autres fichiers de `pam` sont intacts (`rpm -Vv pam` les affiche avec des points).

Sortie enregistrée : [`sorties/rpm-V-pam.txt`](sorties/rpm-V-pam.txt)

### Q6. Téléchargement de zsh et fichiers de configuration
```bash
curl -L -O https://rpmfind.net/linux/centos-stream/10-stream/BaseOS/x86_64/os/Packages/zsh-5.9-14.el10.x86_64.rpm
rpm -qpc zsh-5.9-14.el10.x86_64.rpm
```
![téléchargement zsh](captures/06-download-zsh.png)
![fichiers de configuration de zsh](captures/07-rpm-qpc-zsh.png)

`-p` interroge un fichier `.rpm` (et non la base), et `-c` en liste les fichiers de configuration.

Sortie enregistrée : [`sorties/zsh-config-files.txt`](sorties/zsh-config-files.txt)

### Q7. Vérification de la signature
```bash
rpm -K zsh-5.9-14.el10.x86_64.rpm
rpm -Kv zsh-5.9-14.el10.x86_64.rpm
```
![rpm -K](captures/08-rpm-K-zsh.png)

Les sommes de contrôle (en-tête et contenu) sont toutes `OK` : l'archive est **intacte**. Le résultat global est toutefois `NOT OK` à cause de `NOKEY` : le paquetage est signé avec la clé de CentOS Stream (identifiant `8483c65d`), que je n'ai pas importée. Son **authenticité** ne peut donc pas être vérifiée. Il faudrait importer la clé publique avec `rpm --import`.

### Q8. Installation de zsh avec `--nodeps`
```bash
rpm -ivh --nodeps zsh-5.9-14.el10.x86_64.rpm
```
![installation de zsh](captures/09-rpm-install-zsh.png)

`-i` installe, `-v` détaille, `-h` affiche la progression. `--nodeps` ignore les dépendances manquantes. Cette option est risquée : ce paquetage vient de CentOS Stream 10 et peut ne pas fonctionner correctement sur RHEL 9.

### Q9. Vérifier que zsh est installé
```bash
rpm -q zsh
```
![rpm -q zsh](captures/10-rpm-q-zsh.png)

### Q10. Fichiers fournis par zsh
```bash
rpm -ql zsh
```
![rpm -ql zsh](captures/11-rpm-ql-zsh.png)

### Q11. Désinstallation de zsh
```bash
rpm -e zsh
rpm -q zsh
```
![rpm -e zsh](captures/12-rpm-erase-zsh.png)

`-e` efface le paquetage. `rpm -q zsh` répond ensuite que le paquetage n'est plus installé.

### Q12. Paquetage qui fournit /bin/ls
```bash
rpm -qf /bin/ls
```
![rpm -qf /bin/ls](captures/13-rpm-qf-bin-ls.png)

La commande `/bin/ls` est fournie par le paquetage **`coreutils`**.

### Q13. Installer wireshark avec rpm : pourquoi cela échoue
```bash
curl -L -O https://download.fedoraproject.org/pub/fedora/linux/development/rawhide/Everything/x86_64/os/Packages/w/wireshark-4.6.10-1.fc46.x86_64.rpm
rpm -ivh wireshark-4.6.10-1.fc46.x86_64.rpm
```
![téléchargement wireshark](captures/14-download-wireshark.png)
![erreur de dépendances](captures/15-rpm-wireshark-dependances.png)

L'installation échoue avec `error: Failed dependencies`. **`rpm` ne résout pas les dépendances** : il vérifie seulement leur présence et refuse d'installer un paquetage dont les paquetages ou bibliothèques requis sont absents. Le paquetage utilisé vient de Fedora Rawhide (version de développement) et exige des composants que RHEL 9 ne fournit pas.

---

## Atelier 2 : installation et gestion avec dnf

### Q1. dnf est-il installé ?
```bash
rpm -q dnf
dnf --version
```
![dnf installé](captures/16-dnf-installe.png)

### Q2. Installer wireshark avec dnf
```bash
dnf install -y wireshark
```
![installation de wireshark (1/2)](captures/17-dnf-install-wireshark1.png)
![installation de wireshark (2/2)](captures/17-dnf-install-wireshark2.png)

Cette fois, `dnf` **résout automatiquement les dépendances** : il les cherche dans les dépôts et les installe avec wireshark.

### Q3. Vérifier l'installation
```bash
rpm -q wireshark
```
![rpm -q wireshark](captures/18-rpm-q-wireshark.png)

### Q4. Mises à jour disponibles
```bash
dnf check-update
```
![dnf check-update](captures/19-dnf-check-update.png)

Les dépôts locaux provenant du DVD ne proposent pas de mise à jour.

### Q5. Mise à jour du système
```bash
dnf update -y
```
![dnf update](captures/20-dnf-update.png)

### Q6. Historique, détail et annulation d'une transaction
```bash
dnf history
dnf history info 2
dnf history undo 2
```
![dnf history](captures/21-dnf-history.png)
![dnf history info](captures/22-dnf-history-info.png)
![dnf history undo (1/2)](captures/23-dnf-history-undo1.png)
![dnf history undo (2/2)](captures/23-dnf-history-undo2.png)

La transaction qui a installé wireshark porte l'identifiant **2**. `dnf history info` détaille les paquetages installés, et `dnf history undo` **annule** la transaction : wireshark et les dépendances installées avec lui sont supprimés.

Sortie enregistrée : [`sorties/dnf-history.txt`](sorties/dnf-history.txt)

### Q7. Informations sur zsh
```bash
dnf info zsh
```
![dnf info zsh](captures/24-dnf-info-zsh.png)

`dnf info` fonctionne que le paquetage soit installé ou non.

### Q8. Paquetage fournissant /usr/share/magic
```bash
dnf provides /usr/share/magic
```
![dnf provides](captures/25-dnf-provides-magic.png)

Le fichier est fourni par le paquetage ** file-libs **.

### Q9. Liste des groupes de paquets
```bash
dnf group list
```
![dnf group list](captures/26-dnf-group-list.png)

### Q10. Informations du groupe « System Tools »
```bash
dnf group info "System Tools"
```
![dnf group info](captures/27-dnf-group-info.png)

### Q11. Installation du groupe « System Tools »
```bash
dnf group install -y "System Tools"
```
![installation du groupe (1/2)](captures/28-dnf-group-install1.png)
![installation du groupe (2/2)](captures/28-dnf-group-install2.png)

### Q12. Désinstallation du groupe « System Tools »
```bash
dnf group remove "System Tools"
```
![suppression du groupe (1/2)](captures/29-dnf-group-remove1.png)
![suppression du groupe (2/2)](captures/29-dnf-group-remove2.png)

### Q13. Dépôts actifs
```bash
dnf repolist
```
![dnf repolist](captures/30-dnf-repolist.png)

Sortie enregistrée : [`sorties/repolist.txt`](sorties/repolist.txt)

### Q14. Édition du fichier de configuration des dépôts
```bash
nano /etc/yum.repos.d/local.repo
```
![édition du fichier de dépôt](captures/31-edit-repo-file.png)

Sur une RHEL enregistrée, ce fichier serait `/etc/yum.repos.d/redhat.repo`. Ici, il s'agit du fichier du dépôt local.

### Q15. Désactiver le dépôt AppStream
Dans la section `[local-appstream]`, `enabled=1` devient `enabled=0`.

![désactivation d'AppStream](captures/32-disable-appstream.png)

### Q16. Vérifier la liste des dépôts actifs
```bash
dnf repolist
```
![repolist après désactivation](captures/33-repolist-apres.png)

Seul `local-baseos` reste actif.

### Q17. Réactiver le dépôt avec config-manager
```bash
dnf config-manager --set-enabled local-appstream
```
![config-manager](captures/34-config-manager-enable.png)

Sur RHEL 9, `yum-config-manager` est devenu `dnf config-manager` (paquetage `dnf-plugins-core`).

---

## Atelier 3 : création d'un dépôt de logiciels local

### 1. Installer httpd
```bash
dnf install -y httpd
```
![installation de httpd (1/2)](captures/35-install-httpd1.png)
![installation de httpd (2/2)](captures/35-install-httpd2.png)

### 2. Créer le répertoire du dépôt
```bash
mkdir /var/www/html/mon_depot
```
![mkdir mon_depot](captures/36-mkdir-mon-depot.png)

### 3. Télécharger wireshark sans l'installer
```bash
dnf install --downloadonly --downloaddir=/var/www/html/mon_depot wireshark
```
![downloadonly](captures/37-downloadonly-wireshark.png)

L'option `--downloadonly` télécharge wireshark et ses dépendances dans le dossier indiqué, sans rien installer.

### 4. Créer le dépôt
```bash
dnf install -y createrepo_c
createrepo /var/www/html/mon_depot
```
![createrepo](captures/38-createrepo.png)

`createrepo` génère le dossier `repodata`, qui contient les métadonnées du dépôt.

### 5. Configurer le dépôt
Fichier `/etc/yum.repos.d/mon_depot.repo` :
```ini
[mon_depot]
name=Mon Depot Local
baseurl=file:///var/www/html/mon_depot
gpgcheck=0
enabled=1
```
![mon_depot.repo](captures/39-mon-depot-repo.png)

Fichier : [`configs/mon_depot.repo`](configs/mon_depot.repo)

### 6. Désactiver temporairement les deux dépôts officiels
```bash
dnf config-manager --set-disabled local-baseos local-appstream
```
![désactivation des dépôts officiels](captures/40-disable-depots-officiels.png)

### 7. Installer wireshark depuis le dépôt local
```bash
dnf install -y wireshark
dnf list installed wireshark
dnf info wireshark
```
![installation depuis le dépôt local (1/2)](captures/41-install-wireshark-local1.png)
![installation depuis le dépôt local (2/2)](captures/41-install-wireshark-local2.png)
![vérification de la source](captures/42-verification-depot.png)

La colonne `Repository` affiche `mon_depot` pendant l'installation : wireshark a bien été installé depuis le **dépôt local**. Les dépôts officiels ont ensuite été réactivés.

---

## Remarques
- La VM n'étant pas enregistrée auprès de Red Hat, le DVD d'installation a servi de dépôt local, et les dépôts de l'énoncé (RHEL 8) ont été remplacés par `local-baseos` et `local-appstream`.
- Les paquetages `zsh` et `wireshark` des questions Q6 à Q13 viennent de CentOS Stream 10 et de Fedora Rawhide : ils illustrent les limites de `rpm`, qui ne résout pas les dépendances.
- Les fichiers ont été transférés de la VM vers Windows avec `scp`, puis publiés avec Git for Windows.

## Conclusion
Ce TP m'a permis d'interroger la base RPM (`-q`, `-qi`, `-ql`, `-qf`, `-V`, `-K`), d'installer et de supprimer des paquetages avec `rpm`, de comprendre ses limites face aux dépendances, d'utiliser `dnf` (installation, historique, groupes, dépôts), et de créer un dépôt local avec `createrepo`.
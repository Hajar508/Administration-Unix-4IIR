# TP2-Administration-Unix-GRUB2
# TP 2 : Configuration du Boot Loader GRUB2

**Module :** Administration Unix, 4IIR, EMSI
**Professeur :** M.Noreddine Abghour
**Étudiante :** Hajar Mahraja
**Année :** 2026/2027
**Environnement :** Red Hat Enterprise Linux 9 (VMware Workstation), noyau 5.14.0-687.5.3.el9_8.x86_64

## Objectif
Comprendre le fonctionnement de GRUB2 et la génération de son fichier de configuration `grub.cfg`.

## Structure du dépôt
```
├── README.md      # compte rendu
├── captures/      # captures d'écran numérotées
├── configs/       # fichiers de configuration avant/après modification
└── sorties/       # sorties de commandes
```

---

## Partie 1 : Découverte de GRUB2 et du processus de démarrage

### 1.1 Rôle de GRUB2
GRUB2 est lancé par le firmware (BIOS ou UEFI). Il affiche un menu, charge en mémoire le noyau Linux et l'image `initramfs`, puis passe le contrôle au noyau avec sa ligne de commande.

### 1.2 Mode de démarrage
```bash
[ -d /sys/firmware/efi ] && echo "Mode UEFI" || echo "Mode BIOS (Legacy)"
```
![Mode de démarrage](captures/01-mode-boot.png)

**Résultat :** Mode UEFI. Le fichier de configuration est donc `/boot/efi/EFI/redhat/grub.cfg`.

### 1.3 Contenu de /boot
```bash
ls -l /boot
ls -l /boot/grub2
```
![ls /boot](captures/02-ls-boot.png)
![ls /boot/grub2](captures/03-ls-grub2.png)

| Élément | Rôle |
|---|---|
| `vmlinuz-<version>` | noyau Linux compressé |
| `initramfs-<version>.img` | système de fichiers racine temporaire utilisé au démarrage |
| `loader/entries/` | fichiers BLS : une entrée de démarrage par noyau |
| `grub2/` | `grubenv`, polices, modules, et `grub.cfg` en mode BIOS |

Sortie enregistrée : [`sorties/03-ls-boot.txt`](sorties/03-ls-boot.txt)

### 1.4 Noyau en cours et noyaux installés
```bash
uname -r
rpm -q kernel-core
```
![Noyaux](captures/04-noyaux.png)

`uname -r` donne le noyau en cours d'exécution, `rpm -q kernel-core` liste ceux installés.
Sorties enregistrées : [`sorties/01-uname.txt`](sorties/01-uname.txt), [`sorties/02-kernels.txt`](sorties/02-kernels.txt)

---

## Partie 2 : Analyse de la configuration de GRUB2

`grub.cfg` n'est pas modifié à la main : il est **généré** par `grub2-mkconfig` à partir de `/etc/default/grub` et des scripts de `/etc/grub.d/`.

### 2.1 Le fichier /etc/default/grub
```bash
cat /etc/default/grub
```
![default grub avant](captures/05-default-grub-avant.png)

| Variable | Rôle |
|---|---|
| `GRUB_TIMEOUT` | délai d'affichage du menu avant démarrage automatique |
| `GRUB_DISTRIBUTOR` | nom de la distribution dans le titre des entrées |
| `GRUB_DEFAULT` | entrée par défaut (`saved` : lue dans `grubenv`) |
| `GRUB_DISABLE_SUBMENU` | si `true`, pas de sous-menu pour les anciens noyaux |
| `GRUB_TERMINAL_OUTPUT` | type de sortie du terminal GRUB |
| `GRUB_CMDLINE_LINUX` | paramètres ajoutés à la ligne de commande des noyaux |
| `GRUB_DISABLE_RECOVERY` | désactive les entrées de secours |
| `GRUB_ENABLE_BLSCFG` | utilise la Boot Loader Specification |

### 2.2 Les scripts de /etc/grub.d
```bash
ls -l /etc/grub.d/
```
![grub.d](captures/06-grub-d.png)

Ils sont exécutés dans l'ordre alphabétique : `00_header` (variables de base), `01_users` (mot de passe), `10_linux` (entrées des noyaux via BLS), `30_uefi-firmware` (accès au firmware UEFI), `40_custom` (entrées personnalisées).

---

## Partie 3 : Génération et modification de la configuration

### 3.1 Sauvegardes
```bash
cp -p /etc/default/grub /root/grub.default.bak
cp -p /etc/grub.d/40_custom /root/40_custom.bak
cp -p /boot/grub2/grub.cfg /root/grub.cfg.bak
```
![Sauvegardes](captures/07-sauvegardes.png)

### 3.2 Délai et entrée par défaut
Dans `/etc/default/grub` :
```
GRUB_TIMEOUT=10
GRUB_TIMEOUT_STYLE=menu
GRUB_DEFAULT=1
```
![nano default grub](captures/08-nano-default-grub.png)

- `GRUB_TIMEOUT=10` : menu affiché 10 secondes.
- `GRUB_TIMEOUT_STYLE=menu` : force l'affichage du menu.
- `GRUB_DEFAULT=1` : démarrage par défaut sur la 2ᵉ entrée (la numérotation commence à 0). Valeur d'origine : `saved`.

### 3.3 Entrées personnalisées dans /etc/grub.d/40_custom
```
menuentry "Redemarrer" {
    echo "Redemarrer le systeme..."
    reboot
}
menuentry "Arreter le systeme" {
    echo "Arret du systeme..."
    halt
}
```
![nano 40_custom](captures/09-nano-40custom.png)

### 3.4 Régénération de grub.cfg
```bash
grub2-mkconfig -o /boot/grub2/grub.cfg
grep -n "menuentry" /boot/grub2/grub.cfg
```
![mkconfig](captures/10-mkconfig.png)
![grep menuentry](captures/11-grep-menuentry.png)

### 3.5 Comparaison avant/après
Fichiers : [`configs/grub.avant`](configs/grub.avant), [`configs/grub.apres`](configs/grub.apres), [`configs/40_custom.apres`](configs/40_custom.apres), [`sorties/diff-grub.txt`](sorties/diff-grub.txt).

### 3.6 Vérification au redémarrage
![Menu GRUB après modification](captures/12-menu-avant-e.png)

**Constat :** le menu reste affiché 10 secondes avec les entrées « Redemarrer » et « Arreter le systeme » en fin de liste, et la 2ᵉ entrée est sélectionnée par défaut.

---

## Partie 4 : Réinitialisation du mot de passe root

Cette manipulation permet de reprendre la main sur un système dont on a perdu le mot de passe root.

1. Redémarrer, sélectionner l'entrée du noyau dans GRUB et appuyer sur **e**.
   ![Menu avant e](captures/12-menu-avant-e.png)
2. Ajouter `rd.break` à la fin de la ligne `linux`, puis démarrer avec **Ctrl+x**. Le shell `switch_root:/#` apparaît.
   ![switch_root](captures/13-switch-root.png)
3. Remonter `/sysroot` en lecture/écriture et faire un `chroot` :
   ```bash
   mount -o remount,rw /sysroot
   chroot /sysroot
   ```
   ![chroot](captures/14-chroot.png)
4. Changer le mot de passe :
   ```bash
   passwd
   ```
   ![passwd](captures/15-passwd.png)
5. Demander la relabellisation SELinux, puis quitter :
   ```bash
   touch /.autorelabel
   exit
   exit
   ```
   ![autorelabel](captures/16-autorelabel-exit.png)
6. Connexion en root avec le nouveau mot de passe.
   ![login root](captures/17-login-root.png)

**Explications :**
- `rd.break` interrompt le démarrage dans l'initramfs, avant que `systemd` prenne le contrôle.
- `/sysroot` contient le vrai système, monté en lecture seule : d'où le `remount,rw`.
- `chroot /sysroot` fait de ce système la racine, pour que `passwd` modifie le vrai `/etc/shadow`.
- `/.autorelabel` est nécessaire car `passwd` recrée `/etc/shadow` sans contexte SELinux.

---

## Partie 5 : Protection de GRUB par mot de passe

**Intérêt :** empêcher l'accès au mode mono-utilisateur, à la console GRUB et à des systèmes non sécurisés.

```bash
grub2-setpassword
```
![setpassword](captures/18-setpassword.png)

Le mot de passe est stocké haché (PBKDF2) dans `/boot/grub2/user.cfg`. Pour des raisons de sécurité, le hash est masqué dans la capture et n'est pas publié dans ce dépôt.
![user.cfg (hash masqué)](captures/19-user-cfg.jpg)

Régénération de la configuration :
```bash
grub2-mkconfig -o /boot/grub2/grub.cfg
```
![mkconfig final](captures/20-mkconfig-final.png)

Au redémarrage, la touche **e** demande un identifiant (`root`) et le mot de passe GRUB. Après authentification, l'édition est autorisée :
![édition autorisée](captures/21-edition-autorisee.png)

Suppression de la protection :
```bash
rm /boot/grub2/user.cfg
grub2-mkconfig -o /boot/grub2/grub.cfg
```
![suppression](captures/22-suppression.png)

---

## Difficultés rencontrées
- Le menu GRUB passait trop vite : - Le menu GRUB passait trop vite pour appuyer sur la touche **e** : j'ai appuyé sur une touche dès l'apparition du menu pour figer le compte à rebours (menu réglé sur 10 secondes avec `GRUB_TIMEOUT=10`)
- Clavier QWERTY dans GRUB pour la saisie de `rd.break` et du mot de passe.
- Aucun dépôt `dnf` (VM non enregistrée) : transfert des fichiers vers Windows avec `scp`.

## Conclusion
Ce TP m'a permis de comprendre que `grub.cfg` est généré par `grub2-mkconfig` à partir de `/etc/default/grub` et de `/etc/grub.d/`, de personnaliser le menu de démarrage, de réinitialiser le mot de passe root via `rd.break`, et de protéger GRUB par mot de passe.
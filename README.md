# TP3-Administration-Unix-Systemd
# TP 3 : Configuration des cibles et gestion des services par systemd

**Module :** Administration Unix, 4IIR, EMSI
**Professeur :** M. M.Noreddine Abghour
**Étudiante :** Hajar Mahraja
**Année :** 2026/2027
**Environnement :** Red Hat Enterprise Linux 9 (VMware Workstation), noyau 5.14.0-687.5.3.el9_8.x86_64

## Objectifs
- Comprendre le fonctionnement des cibles (targets) systemd.
- Manipuler les commandes `systemctl` liées aux cibles.
- Gérer les services avec systemd.
- Maîtriser la journalisation (`journalctl`) et le dépannage.

## Structure du dépôt
```
├── README.md      # compte rendu
├── captures/      # captures d'écran numérotées
├── configs/       # script et fichier de service personnalisé
└── sorties/       # sorties de commandes enregistrées
```

---

## Atelier 1 : Bases de systemd et systemctl

### 1.1 Vérifier que le système utilise systemd
```bash
systemctl --version
```
![systemctl --version](captures/01-systemctl-version.png)

La commande affiche la version de systemd installée : le système l'utilise.

### 1.2 Vérifier le gestionnaire de démarrage
```bash
ps aux | head -2
```
![PID 1](captures/02-pid1-systemd.png)

Le processus de PID 1 est `/usr/lib/systemd/systemd` : le système fonctionne avec systemd.

### 1.3 Emplacement des fichiers
```bash
whereis systemd
whereis systemctl
```
![whereis](captures/03-whereis.png)

### 1.4 Temps de démarrage
```bash
systemd-analyze
```
![systemd-analyze](captures/04-systemd-analyze.png)

Elle donne le temps total de démarrage (noyau, initrd, espace utilisateur) et le moment où `graphical.target` est atteint.

### 1.5 Temps passé par chaque service
```bash
systemd-analyze blame
```
![blame](captures/05-analyze-blame.png)

Les services sont triés du plus lent au plus rapide à s'initialiser.

### 1.6 Chaîne critique
```bash
systemd-analyze critical-chain
```
![critical-chain](captures/06-critical-chain.png)

`graphical.target` est atteint à environ 17,7 s. L'unité la plus lente de la chaîne est `plymouth-quit-wait.service` (environ 6,2 s) : Plymouth est l'écran de démarrage animé, et ce service attend sa fin. `@` indique le moment où l'unité devient active, `+` le temps qu'elle a mis à démarrer.

Sorties enregistrées : [`sorties/systemd-analyze.txt`](sorties/systemd-analyze.txt), [`sorties/blame.txt`](sorties/blame.txt), [`sorties/critical-chain.txt`](sorties/critical-chain.txt)

---

## Atelier 2 : Configuration des cibles systemd

| Ancienne commande | Nouvelle commande | Description |
|---|---|---|
| `runlevel` | `systemctl list-units --type target` | liste les cibles chargées |
| `telinit <niveau>` | `systemctl isolate nom.target` | change la cible actuelle |

### 2.1 Cible par défaut
```bash
systemctl get-default
```
![get-default](captures/07-get-default.png)

La commande résout le lien symbolique `/etc/systemd/system/default.target`.

### 2.2 Cibles chargées
```bash
systemctl list-units --type target
```
![list-units](captures/08-list-units-target.png)

Colonnes : `UNIT` (nom), `LOAD` (chargée ou non), `ACTIVE` et `SUB` (états haut et bas niveau), `DESCRIPTION`.

### 2.3 Modifier la cible par défaut
```bash
systemctl set-default multi-user.target
```
![set-default](captures/09-set-default.png)

Le lien `default.target` pointe désormais vers `multi-user.target`. J'ai ensuite remis `graphical.target` comme cible par défaut.

### 2.4 Modifier la cible actuelle
```bash
systemctl isolate multi-user.target
```
![isolate](captures/10-isolate-multi-user.png)

`isolate` active la cible indiquée et ses dépendances, et arrête les autres unités : l'interface graphique est fermée et on obtient une console texte.

```bash
systemctl --no-wall rescue
```
![rescue](captures/11-rescue.png)

Le système passe en **mode secours** (mono-utilisateur). `--no-wall` évite d'envoyer un message aux autres utilisateurs connectés. Retour à l'état normal avec `systemctl isolate graphical.target`.

### 2.5 Unités défaillantes
```bash
systemctl --failed
```
![failed](captures/12-systemctl-failed.png)

### 2.6 Un service est-il activé au démarrage ?
```bash
systemctl is-enabled sshd.service
```
![is-enabled](captures/13-is-enabled-sshd.png)

### 2.7 Un service est-il en cours d'exécution ?
```bash
systemctl status crond.service
```
![status crond](captures/14-status-crond.png)

Le service `crond` est `active (running)` et `enabled`.

Sorties enregistrées : [`sorties/cibles.txt`](sorties/cibles.txt), [`sorties/cible-defaut.txt`](sorties/cible-defaut.txt)

---

## Atelier 3 : Gestion des services par systemctl

### 3.1 Lister les services
```bash
systemctl list-unit-files --type=service
```
![list-unit-files](captures/15-list-unit-files.png)

Les états possibles sont `enabled`, `disabled`, `static` et `masked`. Sortie enregistrée : [`sorties/services.txt`](sorties/services.txt)

### 3.2 Démarrer, redémarrer, arrêter, recharger sshd
```bash
systemctl start sshd.service
systemctl restart sshd.service
systemctl stop sshd.service
systemctl reload sshd.service
```
![start restart stop reload](captures/16-start-restart-stop-reload-sshd.png)

`restart` arrête puis relance le service, alors que `reload` relit la configuration **sans interrompre** le service. Après `stop`, le statut est `inactive (dead)`.

### 3.3 Statut de sshd
```bash
systemctl status sshd.service
```
![status sshd](captures/17-status-sshd.png)

### 3.4 Le service cron est-il actif ?
```bash
systemctl is-active crond.service
```
![is-active](captures/18-is-active-crond.png)

### 3.5 et 3.6 Activer et désactiver au démarrage
```bash
systemctl enable crond.service
systemctl disable crond.service
```
![enable disable](captures/19-enable-disable-crond.png)

`enable` crée un lien symbolique dans `multi-user.target.wants`, `disable` le supprime. Le service `crond` a ensuite été réactivé.

### 3.7 Masquer et démasquer un service
```bash
systemctl mask httpd.service
systemctl start httpd.service
systemctl unmask httpd.service
```
![mask unmask](captures/20-mask-unmask-httpd.png)

`mask` crée un lien vers `/dev/null` : le service ne peut plus être démarré, ni à la main ni par dépendance (`Unit httpd.service is masked`). Un service seulement **désactivé** peut encore être démarré manuellement. Le service `httpd` n'étant pas installé, systemd a affiché `does not exist, proceeding anyway`.

### 3.8 Envoyer un signal à un service
```bash
systemctl kill sshd
systemctl status sshd
```
![kill sshd](captures/21-kill-sshd.png)

`kill` envoie par défaut le signal SIGTERM : le service s'arrête. Il a été redémarré ensuite.

---

## Atelier 4 : Journalisation avec journalctl

### 4.1 Journaux depuis le dernier démarrage
```bash
journalctl -b
```
![journalctl -b](captures/22-journalctl-b.png)

### 4.2 Logs en temps réel
```bash
journalctl -f
```
![journalctl -f](captures/23-journalctl-f.png)

L'option `-f` (*follow*) affiche les nouvelles lignes au fur et à mesure. Arrêt avec Ctrl+C.

### 4.3 et 4.4 Logs du service SSH
```bash
journalctl -u sshd.service
journalctl -u sshd.service -f
```
![journalctl sshd](captures/24-journalctl-sshd.png)

### 4.5 Niveaux de priorité
```bash
journalctl -p err
journalctl -p warning
journalctl -p info
```
![priorités](captures/25-journalctl-priorites.png)

Les niveaux vont de `emerg` à `debug` : `err` n'affiche que les erreurs et plus graves, `info` affiche presque tout.

### 4.6 Logs depuis une date ou une heure
```bash
journalctl --since "today"
journalctl --since "14:00"
journalctl --since "2026-11-28 09:00:00"
```
![since](captures/26-journalctl-since.png)

### 4.7 Nombre d'entrées limité
```bash
journalctl -n 20
```
![n 20](captures/27-journalctl-n20.png)

### 4.8 Formats de sortie
```bash
journalctl -u sshd.service -o json
journalctl -u sshd.service -o json-pretty
journalctl -u sshd.service -o cat
journalctl -u sshd.service -o verbose
```
![json](captures/28-format-json.png)
![json-pretty](captures/29-format-json-pretty.png)
![cat](captures/30-format-cat.png)
![verbose](captures/31-format-verbose.png)

- `json` : une entrée par ligne, pour un traitement automatisé.
- `json-pretty` : le même JSON, indenté et lisible.
- `cat` : seulement les messages.
- `verbose` : toutes les métadonnées.

Extrait enregistré : [`sorties/journal-sshd.txt`](sorties/journal-sshd.txt)

---

## Atelier supplémentaire : création d'un service personnalisé

### 5.1 Le script
Fichier `/usr/local/bin/custom_service.sh` :
```bash
#!/bin/bash
echo "Bonjour depuis le service personnalisé de systemd" > /tmp/custom_service_output.txt
```
![script](captures/32-script-custom-service.png)

Le script est placé dans `/usr/local/bin/` (plutôt que `/root`) pour éviter les blocages de SELinux, et rendu exécutable avec `chmod +x`.

### 5.2 Le fichier de service
Fichier `/etc/systemd/system/custom_service.service` :
```ini
[Unit]
Description=Service personnalisé de test

[Service]
ExecStart=/bin/bash /usr/local/bin/custom_service.sh

[Install]
WantedBy=multi-user.target
```
![fichier service](captures/33-fichier-service.png)
![cat du fichier](captures/33b-cat-fichier-service.png)

- `[Unit]` : description du service.
- `[Service]` : la commande exécutée au démarrage (`ExecStart`).
- `[Install]` : `WantedBy=multi-user.target` fait démarrer le service avec cette cible.

### 5.3 Activation et démarrage
```bash
systemctl daemon-reload
systemctl enable custom_service.service
systemctl start custom_service.service
```
![enable start](captures/34-enable-start-service.png)

`daemon-reload` fait relire à systemd les fichiers d'unités : sans lui, le nouveau service n'est pas vu.

### 5.4 Vérification
```bash
cat /tmp/custom_service_output.txt
systemctl status custom_service.service
```
![vérification](captures/35-verification-service.png)

Le fichier contient bien le message. Le service apparaît `inactive (dead)` avec `status=0/SUCCESS` : le script s'exécute puis se termine, ce qui est normal.

Fichiers : [`configs/custom_service.sh`](configs/custom_service.sh), [`configs/custom_service.service`](configs/custom_service.service), [`sorties/custom_service_output.txt`](sorties/custom_service_output.txt)

---


## Conclusion
Ce TP m'a permis de comprendre le rôle des cibles systemd et de les manipuler (`get-default`, `set-default`, `isolate`, `rescue`), de gérer le cycle de vie des services (`start`, `stop`, `enable`, `mask`, `kill`), d'exploiter les journaux avec `journalctl`, et de créer un service personnalisé.
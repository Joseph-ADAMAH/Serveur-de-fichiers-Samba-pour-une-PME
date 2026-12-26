# Serveur-de-fichiers-Samba-pour-une-PME

Projet du cours *Généralités sur les stockages de l'information*

**Enseignant :** Dr. DJEKI
 
**École :** École Nationale Polytechnique
 
**Année académique :** 2026-2027

**Binôme :** ADAMAH Kouevi Joseph et MAZA Kossivi Renaud

## Objectif

Centraliser les fichiers d'une PME fictive et contrôler les accès de quatre services : Direction, Comptabilité, Ressources Humaines et Technique.

## Architecture

| Machine (VM VirtualBox) | Rôle |
|---|---|
| Ubuntu Server | Serveur Samba (`192.168.56.101`) |
| Windows | Client |
| Ubuntu Desktop | Client |

![Schéma réseau](image/Architecture.jpeg)


## Droits d'accès

Partage `sambashare`, situé dans `/srv/sambashare`.

| Groupe | Son dossier | `dossier_commun` | `comptabilite` |
|---|---|---|---|
| `direction` | lecture et écriture | lecture et écriture | lecture seule |
| `comptabilite` | lecture et écriture | lecture et écriture | (son dossier) |
| `ressources_humaines` | lecture et écriture | lecture et écriture | aucun accès |
| `technique` | lecture et écriture | lecture et écriture | aucun accès |

Tous les utilisateurs appartiennent aussi au groupe `employes`. Leurs comptes n'ont pas de shell (`nologin`).

## Installation

### 1. Paquets et groupes

```bash
sudo apt install samba acl
for g in direction comptabilite ressources_humaines technique employes; do
  sudo groupadd "$g"
done
```

### 2. Utilisateurs (exemple)

```bash
sudo useradd -M -s /usr/sbin/nologin -G direction,employes alice
sudo smbpasswd -a alice
```

### 3. Dossiers et permissions

```bash
sudo mkdir -p /srv/sambashare
cd /srv/sambashare
sudo mkdir -p direction comptabilite ressources_humaines technique dossier_commun
sudo chmod 755 /srv/sambashare

for g in direction comptabilite ressources_humaines technique; do
  sudo chgrp "$g" "$g"
done
sudo chgrp employes dossier_commun

dossiers="direction comptabilite ressources_humaines technique dossier_commun"
sudo chmod 2770 $dossiers
sudo setfacl -d -m g::rwx,o::--- $dossiers

# La direction lit la comptabilité
sudo setfacl -R -m g:direction:rX comptabilite
sudo setfacl -d -m g:direction:rX comptabilite
```

### 4. Configuration (`/etc/samba/smb.conf`)

```ini
[global]
   server min protocol = SMB2
   map to guest = never

[sambashare]
   comment = Samba on Ubuntu
   path = /srv/sambashare
   valid users = @employes
   read only = no
   hide unreadable = yes
   inherit acls = yes
   create mask = 0660
   force create mode = 0660
   directory mask = 2770
   force directory mode = 2770
```

L'extrait `[global]` ne montre que les lignes de sécurité ajoutées.

```bash
testparm
sudo systemctl restart smbd
```

## Connexion

- Windows : `\\192.168.56.101\sambashare`
- Ubuntu : `smb://192.168.56.101/sambashare`

## Avancement

- [x] Groupes, dossiers, permissions et ACL
- [x] 8 utilisateurs (2 par service)
- [x] SMB2 minimum et accès invité refusé
- [ ] Mots de passe robustes
- [ ] Journalisation des accès
- [ ] Pare-feu et protection contre les attaques
- [ ] Sauvegarde complète et incrémentielle
- [ ] Test de restauration
- [x] Tests d'accès pour chaque service

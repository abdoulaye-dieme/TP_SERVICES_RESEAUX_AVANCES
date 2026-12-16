# TP Services Réseaux Avancés (L3 GLSI, 2026-2027)

Dépôt des travaux pratiques du module Services Réseaux Avancés (DGI / ESP, enseignant Dr Gueye).

Binôme pour les TP DHCP, RDP, SSH et VNC/noVNC : Ahmed Mouhamed Moustapha Diop et Abdoulaye Diémè.
Le TP DNS est un travail de groupe (groupe 10).

## 1. Contenu du dépôt

| TP | Dossier | Service | État | Documentation |
|---|---|---|---|---|
| DNS (BIND9) | `TP-DNS-BIND/` | Cache, zones directe et inverse, intégration Kea, serveur secondaire, TSIG, pare-feu | Réalisé (travail de groupe 10) | [README](TP-DNS-BIND/README.md) |
| DHCP (Kea) | `TP_DHCP-KEA/` | Pool, réservation par MAC, cycle DORA, backend MariaDB, API REST | Réalisé | [README](TP_DHCP-KEA/README.md) |
| SSH | `TP_SSH/` | Installation, connexion par mot de passe et par clé, tunnels | Réalisé | [README](TP_SSH/README.md) |
| RDP | `TP_RDP/` | Bureau à distance, VirtualBox VRDE, clients mstsc et FreeRDP | Partiel : serveur Windows impossible en édition Home | [README](TP_RDP/README.md) |
| VNC et noVNC | `TP_VNC_NOVNC/` | Serveur TigerVNC, tunnel SSH, accès par navigateur | Réalisé ; redémarrage à vérifier | [README](TP_VNC_NOVNC/README.md) |

## 2. Services et ports

| Service | Port | Chiffré |
|---|---|---|
| DHCP (Kea) | UDP 67 / 68 | Non |
| DNS (BIND9) | UDP et TCP 53 | Non |
| SSH | TCP 22 | Oui |
| RDP | TCP 3389 | Oui (TLS) |
| VNC (display :2) | TCP 5902 | Non, sauf tunnel SSH |
| noVNC (websockify) | TCP 6080 | Non, sauf tunnel SSH |

## 3. Adressage utilisé

- **Réseau DHCP et DNS** : `192.168.10.0/24` (réseau interne VirtualBox), serveur DHCP et DNS sur `192.168.10.1` (TP DHCP) et `192.168.10.10` (TP DNS).
- **Réseau du domicile** : `192.168.2.0/24` (pont Wi-Fi), pour SSH, RDP, VNC et noVNC.

## 4. Attendus de l'enseignant

- Les fichiers de configuration sont versionnés dans le dépôt : `kea-dhcp4.conf`, zones DNS, `smb.conf`, `sshd_config`.
- Aucun mot de passe dans le dépôt, les captures ou les rapports.
- Démonstration devant l'enseignant : les tests sont rejoués, et un utilisateur ou un poste est ajouté en direct.
- Un test annoncé comme réussi qui échoue en démonstration vaut 0.
- Deux rendus identiques valent 0 : chaque membre rédige ses réponses individuelles.

## 5. Vérifications avant démonstration

**DHCP (Kea)**
```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
systemctl is-active kea-dhcp4-server
```
Le client Debian doit recevoir `192.168.10.50` (réservation) après une reconnexion de son interface.

**DNS (BIND9)**
```bash
sudo named-checkconf
sudo named-checkzone groupe10.lab /etc/bind/zones/db.groupe10.lab
dig @192.168.10.10 www.groupe10.lab +short
```

**SSH**
```bash
ssh diopa@192.168.2.114
ssh abdoulaye@192.168.2.115        # sans mot de passe, avec la clé ed25519
```

**RDP** : réactiver le serveur VRDE avant la démonstration, car il est désactivé après les tests :
```powershell
VBoxManage controlvm "Ubuntu 26.04" vrde on
```
Puis se connecter avec mstsc à `192.168.2.102:3389`.

**VNC et noVNC**
```bash
systemctl is-active vncserver@2 novnc
ss -tln | grep -E '5902|6080'
```
Ouvrir `http://192.168.2.115:6080/vnc.html` dans le navigateur.

## 6. Sécurité

- Les mots de passe de laboratoire sont remplacés par des marqueurs (`<mot_de_passe_base_kea>`, `<mot_de_passe_api>`) dans les fichiers versionnés.
- Le RDP de VirtualBox n'a pas d'authentification (`vrdeauthtype = null`) : il est désactivé après chaque test.
- Les clés privées SSH ne sont jamais versionnées ; seule la clé publique est copiée.

# tp-virtualbox-ubuntu
# TP VirtualBox – Ubuntu Server

## 1. Installation d'Ubuntu Server

Une machine virtuelle nommée `srv-web` a été créée avec VirtualBox.

- Système : Ubuntu Server
- Mémoire RAM : 2048 Mo
- Processeurs : 2
- Disque virtuel : 20 Go

Le serveur Ubuntu a été installé avec succès.

## 2. Accès SSH

Le serveur SSH a été installé et activé pendant l'installation d'Ubuntu.

La connexion SSH depuis Windows fonctionne.

## 3. Modes réseau VirtualBox

| Mode | Explication |
|---|---|
| NAT | Permet à la VM d'accéder à Internet via l'hôte. |
| Accès par pont | Connecte la VM directement au réseau physique. |
| Réseau NAT | Permet à plusieurs VM de communiquer et d'accéder à Internet. |
| Host-only | Permet la communication entre l'hôte et les VM. |
| Réseau interne | Permet la communication entre VM sur un réseau isolé. |

## 4. Redirection de port NAT

Une règle de redirection a été configurée :

- Port Windows : 2222
- Port Ubuntu : 22
- Protocole : TCP

La connexion SSH fonctionne avec cette commande :

`ssh -p 2222 inaya@127.0.0.1`

## 5. Instantané et restauration

Un instantané nommé `base-propre` a été créé.

Une panne a été simulée, puis la machine virtuelle a été restaurée à son état initial.

La restauration a réussi.

## 6. Clone lié

Un clone lié nommé `srv-web2` a été créé à partir de l'instantané `base-propre`.

La commande suivante a été utilisée :

`VBoxManage clonevm srv-web --name srv-web2 --snapshot "base-propre" --options link --register`

Les deux machines virtuelles `srv-web` et `srv-web2` apparaissent dans la liste VirtualBox.

## Conclusion

Ce TP m'a permis d'apprendre à installer Ubuntu Server, à configurer SSH et les réseaux VirtualBox, à créer des instantanés et à réaliser un clone lié.

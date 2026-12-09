---
title: "Atelier : Configurer un réseau IP avec GNS3"
description: "Configurer des adresses IPv4 statiques et faire communiquer des machines dans un réseau simulé avec GNS3."
show_toc: true
---

## Introduction

Avec GNS3 (Graphical Network Simulation 3) tu vas apprendre à créer un réseau, et à faire communiquer les éléments qui le composent.  
Le but de cet atelier est de te faire configurer des adresses IPv4 statiques, explorer la notion de réseau, et de manipuler GNS3.  
Les VPCS (ou ***Virtual PC Simulator***) sont les ***ordinateurs clients*** inclus de base avec GNS3. Avec ceux-ci, tu vas pouvoir configurer des adresses IP, des masques, etc. Tu vas pouvoir également exécuter des commandes comme **ping**. Tu auras toute la liste des commandes en tapant "**?**" dans une console de VPCS.

## 🤓 Objectifs

- ✅ Pratiquer la configuration d'une interface réseau
- ✅ Mettre en place un réseau IPv4 entre 2 machines
- ✅ Faire communiquer ces 2 machines entre elles
- ✅ Utiliser les commandes réseau de base (`ip`, `ping`...)

## 📚 Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "GNS3 : Graphical Network Simulator-3"](https://simplonco.github.io/infra-gns3-graphical-network-simulator-3/)

---

## ✔️ Prérequis

Logiciels installés sur ta machine hôte :

* GNS3, avec un template Alpine Linux installé
* Wireshark

Les expérimentations pratiques ont été réalisées et testées sous **Ubuntu 22.04**.  
GNS3 est indépendant de l'OS sur lequel il est installé. Malgré cela, si tu utilises une autre version ou un autre OS, des différences peuvent alors apparaître et il y aura peut-être des ajustements à faire.

## 👉 Création d'un réseau simple avec 2 VPCS

### ⚙️ Configuration du réseau

Voici le schéma du réseau que tu vas réaliser :

![](images/gns3-deux-vpcs-relies.png)

Voici le plan d'adressage :

| Matériel | Adresse IP |  Masque de sous-réseau |
| ------ | ------ | ------ |
| PC1 | 10.1.1.1 | 255.255.255.0 |
| PC2 | 10.1.1.2 | 255.255.255.0 |

Manipulations pratiques :

* Mettre 2 VPCS dans la fenêtre projet de GNS3
* Les renommer PC1 et PC2
* Les relier par un câble
* Allumer les VPCS
* Ouvrir les consoles de chaque VPCS

La configuration réseau se fera sous la forme :

* `ip adresseIP masqueIP passerelleIP`
* OU `ip adresseIP/CIDR passerelleIP`

Soit pour **PC1** :

```text
PC1> ip 10.1.1.1 255.255.255.0 10.1.1.254
```

Ou bien :

```text
PC1> ip 10.1.1.1/24 10.1.1.254
```

> ℹ️ Dans cet atelier, tu n'es pas obligé de configurer une passerelle

Pour connaître la configuration :

```text
PC1> show ip
```

Une fois PC1 configuré, fais les mêmes actions de configuration réseau pour **PC2**.

### 💬 Test de connectivité réseau

On doit pouvoir faire un ping entre PC1 et PC2.

Sur PC1 :

```text
PC1> ping 10.1.1.2
84 bytes from 10.1.1.2 icmp_seq=1 ttl=64 time=0.098 ms
84 bytes from 10.1.1.2 icmp_seq=2 ttl=64 time=0.209 ms
84 bytes from 10.1.1.2 icmp_seq=3 ttl=64 time=0.197 ms
84 bytes from 10.1.1.2 icmp_seq=3 ttl=64 time=0.197 ms
PC1>
```

Faire la même chose sur PC2 en faisant un ping vers PC1.

Dans le cadre de cette configuration IP, le ping de PC2 vers PC1 doit être fonctionnel.  
Néanmoins, dans des cas de configuration précis, cette réciprocité n'est pas automatique.
{:.alert-info}

### 💾 Sauvegarde de la configuration

Pour sauvegarder la configuration sur PC1 :

```text
PC1> save
Saving startup configuration to startup.vpc
.  done
PC1>
```

Faire la même chose sur PC2.

> ℹ️ Tu peux aussi enregistrer la configuration à partir du menu ***edit config*** de chaque matériel.

Tu viens de faire communiquer tes 2 machines !

### 🔬 Ajout d'un switch au réseau

Voici le schéma du réseau que tu vas réaliser :

![](images/gns3-deux-vpcs-switch.png)

* Ajouter un switch de type **Ethernet Switch** sur le plan.
* Supprimer le câble qui relie les 2 PC et relier chaque PC à l'un des ports du switch.
* Sans changer la configuration des 2 VPCS, vérifier que le ping fonctionne toujours.

### 🔍 Utilisation de Wireshark pour analyser le réseau

**Analyse réseau 1**

* En cliquant sur l'un des câbles qui relient les VPCS au switch, cliquer sur `Start capture`
* Wireshark va s'ouvrir et la capture va commencer (sniff réseau).
* Lance un **ping** de **PC1** vers **PC2** et de **PC2** vers **PC1**.
* Examine ce qui se passe sur les machines (dans leur console) et sur le réseau avec Wireshark.

**Analyse réseau 2**

* Maintenant configurer un des VPCS sur un réseau IP différent
* Reproduire l'expérience du ping. Que constates-tu ?

**Analyse réseau 3**

* Maintenant configurer un VPCS pour qu'il soit sur le même réseau que le second, mais le second pour qu'il ne soit pas sur le même réseau  
  Par exemple :  
  Le premier en 10.0.0.200/24 et le second en 10.0.0.1/25
* Reproduire l'expérience du ping
* Que constates-tu et pourquoi as-tu ce résultat ?

Si tu ne l'as pas fait, créer des configurations statiques (pour qu'elles restent à chaque démarrage) en mettant toutes les machines sur le même réseau.

> Cela se fait en allant dans `Edit Config` dans le menu (bouton droit de la souris) des VPCS.

## 👉 Création d'un réseau avec 2 machines Alpine Linux

Récupère le projet ci-dessous et ouvre-le dans GNS3.

[BasicNetwork.gns3project](https://github.com/WildCodeSchool/TSSR_Resources/raw/main/Ressources_ateliers/BasicNetwork.gns3project)
{:.alert-info}

Une fois le projet ouvert, tu dois voir deux machines Linux (Alpine) connectées à un switch.

Si tu as une erreur à l'ouverture du projet, installe le template pour une machine **Alpine**.
{:.alert-warning}

### ⚙️ Configuration du réseau

Une fois le projet ouvert, démarre les machines.  
Tous les points d'interconnexion entre les machines et le switch doivent être verts.

Tu peux ensuite ouvrir un terminal pour chaque machine en effectuant un clic droit dessus et en sélectionnant **Console** ou **Custom Console**.

Une fois connecté à une machine, tu peux vérifier l'état de l'interface réseau avec la commande `ip a` :

```bash
alpine:~# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 0c:ac:14:5b:00:00 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::eac:14ff:fe5b:0/64 scope link 
       valid_lft forever preferred_lft forever
```

Comme tu peux le voir, l'interface réseau `eth0` n'a pas d'adresse IPv4, car elle n'est pas encore configurée.

Tu peux paramétrer une adresse IP avec la commande `ip` par exemple `ip 192.168.1.1 255.255.255.0`, mais cette configuration ne persistera pas après le redémarrage de la machine, n'hésite pas à faire le test.

Tu peux voir la configuration de l'interface réseau dans le fichier `/etc/network/interfaces` :

```bash
alpine:~# cat /etc/network/interfaces
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet manual
# DHCP
#iface eth0 inet dhcp
# Static
#iface eth0 inet static
#    address IP_ADDRESS/MASK
#    gateway GW_IP_ADDRESS
#    dns-nameserver DNS_IP_ADDRESS
```

Comme tu peux le voir, l'interface réseau `eth0` est configurée en manuel.

L'interface n'est pas en DHCP et aucune adresse IP n'est configurée en statique (le caractère `#` permet de commenter une ligne).

Tu vas configurer l'interface réseau en IPv4 statique avec l'adresse `192.168.1.20` et un masque `24` (ou `255.255.255.0`).

Rappel : le masque permet de définir la taille du réseau. Un masque `24` permet d'avoir `256` adresses IP dans le réseau, dont `254` utilisables pour les machines (1 est réservée pour le réseau et 1 pour le broadcast).

Tu peux donc configurer l'interface réseau en IPv4 statique en modifiant le fichier `/etc/network/interfaces`. Sur cette machine, seul l'éditeur `vi` est installé, tu peux donc l'utiliser pour modifier le fichier.

On peut configurer la passerelle et le serveur DNS sur ce même fichier. Toutefois, nous ne le ferons pas pour le moment, car nous n'en avons pas besoin.

Si tu as besoin de comprendre un peu mieux comment fonctionne `vi`, tu peux consulter ce lien.

[https://www.redhat.com/sysadmin/introduction-vi-editor](https://www.redhat.com/sysadmin/introduction-vi-editor)
{:.alert-info}

Pour rappel, tu peux utiliser la touche `i` pour passer en mode édition, puis la touche `ESC` pour revenir en mode commande.  
Enfin, tu peux utiliser la commande `:wq` pour enregistrer et quitter le fichier.

```bash
alpine:~# vi /etc/network/interfaces
```

Une fois le fichier ouvert, tu peux modifier la configuration de l'interface réseau comme ceci :

```bash
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
address 192.168.1.20/24
gateway 192.168.1.1
```

Tu vas ensuite configurer le serveur DNS en modifiant le fichier `/etc/resolv.conf` :

```bash
alpine:~# vi /etc/resolv.conf
nameserver 1.1.1.1
nameserver 8.8.8.8
```

Tu peux ensuite redémarrer l'interface réseau pour prendre en compte les modifications :

```bash
alpine:~# ifdown eth0 && ifup eth0
```

Ces commandes permettent de désactiver (`ifdown`) puis d'activer (`ifup`) l'interface réseau `eth0`, ce qui permet de prendre en compte les modifications apportées au fichier `/etc/network/interfaces`.

Tu peux ensuite vérifier que l'interface réseau est bien configurée avec la commande `ip a` :

```bash
alpine:~# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 0c:ac:14:5b:00:00 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.20/24 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::eac:14ff:fe5b:0/64 scope link 
       valid_lft forever preferred_lft forever
```

Tu peux maintenant reproduire la même configuration sur la deuxième machine.

Attention : les adresses IP doivent être différentes pour chaque machine mais dans le même sous-réseau (ex : 192.168.1.20 et 192.168.1.21) !
{:.alert-warning}

### 💬 Test du réseau

Nous allons maintenant pouvoir tester le réseau en effectuant un ping entre les deux machines.

Pour cela, tu peux utiliser la commande `ping`, par exemple depuis la première machine :

```bash
alpine:~# ping 192.168.1.21
PING 192.168.1.21 (192.168.1.21): 56 data bytes
64 bytes from 192.168.1.21: seq=0 ttl=64 time=1.432 ms
64 bytes from 192.168.1.21: seq=1 ttl=64 time=1.754 ms
64 bytes from 192.168.1.21: seq=2 ttl=64 time=1.614 ms
64 bytes from 192.168.1.21: seq=3 ttl=64 time=1.568 ms
```

Cette commande permet d'envoyer des paquets ICMP (Internet Control Message Protocol) à une adresse IP. Si la machine cible répond, alors le ping est réussi.

Sous Linux, la commande continue d'envoyer des paquets tant que tu ne l'arrêtes pas avec la combinaison de touches <kbd>CTRL</kbd> + <kbd>C</kbd>.
{:.alert-info}

---

## 💪 Conclusion

Tu as réussi l'atelier si tu es en mesure d'effectuer des pings entre les deux VPCS et les deux machines Alpine Linux.

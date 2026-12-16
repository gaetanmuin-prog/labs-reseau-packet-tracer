# 🏠 Labo 01 · Réseau domestique

- **Cours** : Premiers pas avec Cisco Packet Tracer (Cisco Networking Academy), module 2
- **Outil** : Cisco Packet Tracer, espace de travail Logique

## 🎯 Objectif

Construire le réseau d'une maison, configurer un poste filaire et un portable en Wi-Fi, puis vérifier qu'ils accèdent à Internet.

## 🗺️ Topologie

![Schéma du réseau domestique](topologie.png)

```
PC ──(câble droit)──┐
                    Routeur sans fil ──(câble droit)── Modem câble ──(coaxial)── Internet (FAI)
Portable ┈┈(Wi-Fi)┈┈┘
```

## 🧱 Construction

| Équipement | Où le trouver dans Packet Tracer |
|---|---|
| PC | End Devices → End Devices → PC |
| Portable | End Devices → End Devices → Laptop |
| Routeur sans fil | Network Devices → Wireless Devices |
| Modem câble | Network Devices → WAN Emulation → Cable Modem |
| Internet (FAI) | Network Devices → WAN Emulation → Cloud |

| Liaison | Câble | Ports |
|---|---|---|
| PC → Routeur sans fil | Cuivre droit | FastEthernet0 → Ethernet 1 |
| Routeur sans fil → Modem | Cuivre droit | Internet → Port 1 |
| Modem → Internet | Coaxial | Port 0 → Coaxial 7 |

Chaque équipement est renommé dans l'onglet **Config**, champ **Display Name**.

## ⚙️ Configuration

**PC (filaire)**
- Desktop → IP Configuration : **DHCP** activé, l'adresse IPv4 est attribuée par le routeur sans fil.

**Portable (Wi-Fi)**
1. Onglet Physical : éteindre le portable.
2. Remplacer le module Ethernet par le module sans fil **WPC300N**.
3. Rallumer, puis Desktop → PC Wireless : connexion au réseau **HomeNetwork**.

## ✅ Tests

| Test | Commande / action | Résultat attendu |
|---|---|---|
| Adresse IP du PC | `ipconfig /all` | Adresse en `192.168.0.x` reçue par DHCP |
| Accès à Internet (PC) | `ping cisco.com` | 4 réponses |
| Accès web (portable) | Navigateur → `cisco.srv` | La page s'affiche |

## 💡 Ce que j'en retiens

- Un réseau de maison suit toujours la même chaîne : appareils → routeur sans fil → modem → fournisseur d'accès.
- Le **DHCP** du routeur évite de configurer chaque adresse à la main ; `ipconfig /all` pour vérifier, `ping` pour tester.
- Une adresse IP, c'est une rue et un numéro : dans `192.168.0.2`, la rue est `192.168.0`, le numéro est `2`. Le masque dit où s'arrête le nom de la rue, la passerelle est le carrefour vers l'extérieur.
- Pour passer un portable en Wi-Fi dans Packet Tracer, on change sa carte réseau **appareil éteint**, comme sur du vrai matériel.

## 📁 Fichiers

- `topologie.png` : schéma du réseau
- `reseau-domestique.pkt` : le réseau Packet Tracer, à ouvrir avec Cisco Packet Tracer (ajout prochainement)

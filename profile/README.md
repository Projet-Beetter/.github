<p align="center">
  <img src="Logo_Beetter.svg" alt="Beetter" width="320" />
</p>

**Beetter** est un système de monitoring de ruches connectées, développé dans le cadre d'un projet étudiant à l'[ESIEE Paris](https://www.esiee.fr/).

Il permet aux apiculteurs de suivre en temps réel l'état de leurs ruches : température, humidité, activité sonore, luminosité — et de détecter automatiquement des événements critiques comme l'essaimage, la présence d'un prédateur ou l'absence de reine.

---

## Architecture

```
Ruche (ESP32)  ──LoRa──►  Raspberry Pi  ──réseau──►  Serveur central
  Beetter-Hive              Beetter-Home               Beetter-Server
                                                             │
                                                    Application mobile
                                                       Beetter-Mobile
```

---

## Dépôts

| Dépôt | Description | Accès |
|---|---|---|
| [Beetter-Hive](https://github.com/Projet-Beetter/Beetter-Hive) | Firmware ESP32 — capteurs, MFCC, transmission LoRa | Public |
| [Beetter-Home](https://github.com/Projet-Beetter/Beetter-Home) | Application Flask sur Raspberry Pi + récepteur LoRa | Public |
| [Beetter-Server](https://github.com/Projet-Beetter/Beetter-Server) | Serveur central Flask — API, PostgreSQL, InfluxDB | Public |
| [Beetter-Mobile](https://github.com/Projet-Beetter/Beetter-Mobile) | Application mobile Flutter (Android & iOS) | Public |
| [Beetter-AI](https://github.com/Projet-Beetter/Beetter-AI) | Module IA — détection d'anomalies sonores (PyTorch) | Privé |
| [Beetter-Website](https://github.com/Projet-Beetter/Beetter-Website) | Site web vitrine | Privé |
| [Beetter-Dev-Tools](https://github.com/Projet-Beetter/Beetter-Dev-Tools) | Simulateur de données capteurs pour le développement | Privé |
| [Beetter-Technical-Documentation](https://github.com/Projet-Beetter/Beetter-Technical-Documentation) | Documentation technique pour les contributeurs | Privé |
| [Beetter-User-Documentation](https://github.com/Projet-Beetter/Beetter-User-Documentation) | Documentation utilisateur | Public |

---

## Stack technique

| Domaine | Technologies |
|---|---|
| Firmware | C++ · Arduino · ESP32-C6 · LoRa |
| Backend | Python · Flask 3 · PostgreSQL · InfluxDB |
| Mobile | Flutter · Dart · Riverpod |
| IA | PyTorch · scikit-learn · MFCC |
| Déploiement | Docker · Gunicorn |

---

## Licences

Les dépôts publics sont publiés sous licence **CC BY-NC 4.0** (sauf Beetter-AI : **CC BY-NC-SA 4.0**).
Usage non commercial uniquement — attribution requise.

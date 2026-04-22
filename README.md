Auteur : Dembele yacouba et Kouaho akobe frejus 

# TP1 IoT — Stack MQTT + InfluxDB + Grafana

## Description
Stack IoT complète simulant un capteur ESP32+DHT22 à Abidjan.

## Architecture
ESP32 (simulé) → Mosquitto → Telegraf → InfluxDB → Grafana

## Prérequis
- Docker Desktop
-plateformio et wokwi installer 



## Démarrage
```bash
docker-compose up -d

- se rendre sur influxdb pour lancer les requetes avec les identifiants du tp 



## Accès
- InfluxDB : http://localhost:8086
- Grafana  : http://localhost:3000

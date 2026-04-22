Auteur : Dembele yacouba et Koua frejus 

# TP1 IoT — Stack MQTT + InfluxDB + Grafana

## Description
Stack IoT complète simulant un capteur ESP32+DHT22 à Abidjan.

## Architecture
ESP32 (simulé) → Mosquitto → Telegraf → InfluxDB → Grafana

## Prérequis
- Docker Desktop



## Démarrage
```bash
docker-compose up -d


## Accès
- InfluxDB : http://localhost:8086
- Grafana  : http://localhost:3000
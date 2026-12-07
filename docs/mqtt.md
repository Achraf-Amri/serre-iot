# Documentation MQTT : Projet 1 (serre)

Préfixe standard : `iot/groupe1/serre`.
En simulation, l'ESP32 utilise `iot/achraf-privat/groupe1/serre` sur le broker public ; un pont Mosquitto traduit le préfixe.

## Topics

| Topic | Sens | QoS | Retain | Contenu |
|---|---|---|---|---|
| `/telemetry` | ESP32 vers Node-RED | 0 | non | Mesures (période réglable, 5 s par défaut) |
| `/state` | ESP32 vers Node-RED | 1 | oui | Mode, états appliqués et paramètres |
| `/status` | ESP32 vers Node-RED | 1 | oui | `online` / `offline` (Last Will, keepalive 15 s) |
| `/alerts` | ESP32 vers Node-RED | 1 | non | Événements avec cause et état |
| `/cmd` | Node-RED vers ESP32 | 1 | non | Mode et commandes des LED |
| `/config/set` | Node-RED vers ESP32 | 1 | non | Seuils et période de publication |

## /telemetry

```json
{
  "seq": 42,
  "ts": 1796480129,
  "uptime_s": 210,
  "temperature": {"value": 24.0, "unit": "°C", "valid": true},
  "pressure":    {"value": 1013.3, "unit": "hPa", "valid": true},
  "soil_index":  {"value": 45, "unit": "%", "valid": true, "adc": 2033}
}
```

- `seq` augmente à chaque message : un saut signale des messages perdus, un retour en arrière un redémarrage.
- `value` vaut `null` et `valid` vaut `false` si la lecture est invalide.
- `soil_index` est un indice **relatif** (0 = référence sèche, 100 = référence humide), pas un pourcentage d'eau.
- `ts` est l'heure UTC en secondes, `0` tant que l'ESP32 n'est pas synchronisé (SNTP).

## /state

```json
{
  "ts": 1796480129,
  "mode": "AUTO",
  "pump": false,
  "vent": false,
  "params": {"soil_dry_threshold": 30, "temp_threshold": 30, "publish_period_s": 5}
}
```

Publié à chaque changement, après chaque commande (acceptée ou refusée) et à chaque reconnexion MQTT.
Il reflète l'état réellement appliqué aux LED : seul ce message fait foi pour l'affichage.

## /status

Charge utile : `online` ou `offline`.
`online` est publié par l'ESP32 à chaque connexion ; `offline` est publié par le broker (Last Will) environ 20 s après une coupure brutale.

## /alerts

```json
{"ts": 1796480129, "type": "soil_dry", "cause": "indice sol 25 % < seuil 30 %", "state": "active"}
```

| `type` | Signification | `state` |
|---|---|---|
| `soil_dry` | Sol sec (indice sous le seuil) | `active` / `cleared` |
| `temp_high` | Température au-dessus du seuil | `active` / `cleared` |
| `sensor_soil` | Lecture ADC du sol invalide | `active` / `cleared` |
| `sensor_bmp` | Lecture BMP180 invalide | `active` / `cleared` |
| `cmd_rejected` | Commande refusée (cause indiquée) | `active` |
| `config_rejected` | Configuration refusée (cause indiquée) | `active` |

## /cmd (Node-RED vers ESP32)

| Message | Effet |
|---|---|
| `{"mode":"AUTO"}` | Passe en AUTO ; pompe et ventilation repartent éteintes |
| `{"mode":"MANUEL"}` | Passe en MANUEL |
| `{"pump":true}` / `{"pump":false}` | Commande la LED verte, **MANUEL uniquement** |
| `{"vent":true}` / `{"vent":false}` | Commande la LED jaune, **MANUEL uniquement** |

Refus (alerte `cmd_rejected`, état inchangé) : `mode` autre que `AUTO` ou `MANUEL` (« mode invalide »),
commande de LED en AUTO, valeur non booléenne, message non JSON.

## /config/set (Node-RED vers ESP32)

| Champ | Plage | Défaut |
|---|---|---|
| `soil_dry_threshold` | 0 à 100 (%) | 30 |
| `temp_threshold` | 0 à 80 (°C) | 30 |
| `publish_period_s` | 1 à 3600 (s) | 5 |

Si un seul champ est hors plage, **aucun** champ du message n'est appliqué (alerte `config_rejected`).
Le curseur du dashboard limite la période à 1 à 60 s.

## Principe commande / confirmation

```
dashboard : demande ──► /cmd ou /config/set ──► ESP32 : valide et applique ──► /state ──► dashboard : affichage
```

Le dashboard ne met jamais à jour un voyant ou un réglage à partir de sa propre demande, seulement à partir de `/state`.

## Données anciennes

Le dashboard mémorise l'heure de la dernière `/telemetry` et signale « DONNÉES ANCIENNES » au bout de 3 fois la période de publication.
Ce signal est distinct de `/status = offline`, qui indique la disparition du client MQTT.
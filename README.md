# Projet 1 : Serre intelligente connectée

ESP32 (ESP-IDF 5.5) + MQTT (Mosquitto) + supervision Node-RED (FlowFuse Dashboard 2.0).
Validation par simulation Wokwi (VS Code).

## Contenu

| Fichier | Rôle |
|---|---|
| `main/main.c` | Acquisition, filtrage, calibration, décisions AUTO/MANUEL, OLED, publications |
| `main/net.c`, `main/net.h` | Wi-Fi, client MQTT, Last Will, abonnements |
| `diagram.json`, `wokwi.toml` | Circuit et configuration de la simulation |
| `mosquitto/mosquitto.conf` | Broker local + pont vers le broker public (simulation) |
| `node-red/flows.json` | Flux Node-RED et dashboard |
| `docs/mqtt.md` | Documentation MQTT (topics, JSON, commandes) |

## Prérequis

- VS Code avec les extensions **ESP-IDF** (v5.5) et **Wokwi Simulator** (licence gratuite)
- **Mosquitto** (Windows, 2.x)
- **Node.js** et **Node-RED**, avec le paquet `@flowfuse/node-red-dashboard` (Menu, Manage palette, Install)

## Lancement (dans cet ordre)

1. **Mosquitto**, dans un terminal CMD :
   ```
   cd "C:\Program Files\Mosquitto"
   mosquitto.exe -c <chemin du projet>\mosquitto\mosquitto.conf -v
   ```
   Vérifier `Received CONNACK on connection local.mosq-serre-7391` (le pont est établi).
2. **Node-RED** : lancer `node-red`, ouvrir http://127.0.0.1:1880, menu, **Importer**, `node-red/flows.json`, puis **Déployer**.
   L'onglet **Topics serre** est un faux ESP32 pour les tests sans carte : il doit rester **désactivé**.
3. **Dashboard** : http://127.0.0.1:1880/dashboard/page1
4. **ESP32** : ouvrir le projet dans VS Code, compiler (`Ctrl+E` puis `B`), puis `Ctrl+Shift+P`, **Wokwi: Start Simulator**.

## Pourquoi un broker public et un pont ?

La version gratuite de Wokwi ne donne pas à l'ESP32 simulé l'accès au PC (la passerelle privée est payante).
L'ESP32 simulé se connecte donc à `broker.hivemq.com` avec un préfixe unique, `iot/achraf-privat/groupe1/serre`.
Le pont de `mosquitto.conf` recopie les messages vers le Mosquitto du PC et traduit le préfixe en `iot/groupe1/serre`.
Node-RED parle uniquement au Mosquitto local.

Pour utiliser un autre préfixe, le changer à **deux endroits** : `TOPIC_PREFIX` dans `main/net.c`
et la ligne `topic ...` de `mosquitto/mosquitto.conf`. Ne publier aucune donnée sensible sur ce broker public.

## Sur le matériel réel

Dans `main/net.c`, mettre `SIMULATION` à `0`, renseigner `WIFI_SSID`, `WIFI_PASS` et l'adresse IP du PC
dans `BROKER_URI`. Le préfixe devient `iot/groupe1/serre` et le pont n'est plus nécessaire
(ouvrir le port 1883 dans le pare-feu Windows et utiliser un `mosquitto.conf` avec `listener 1883` et `allow_anonymous true`).

## Brochage (simulation)

| Élément | GPIO |
|---|---|
| I²C SDA (OLED 0x3C, BMP180 0x77) | 21 |
| I²C SCL | 22 |
| Sonde de sol (potentiomètre, ADC1) | 34 |
| LED verte (pompe simulée) | 26 |
| LED jaune (ventilation simulée) | 27 |
| Bouton rouge (calibration sol sec) | 32 |
| Bouton bleu (calibration sol humide) | 33 |

## Calibration du sol

1. Placer la sonde sur la référence **sèche**, attendre la stabilisation de `ADC brut`, appuyer sur le bouton **rouge**.
2. Placer la sonde sur la référence **humide**, appuyer sur le bouton **bleu**.
3. L'indice relatif vaut `100 × (ADC_sec − ADC) / (ADC_sec − ADC_humide)`, borné entre 0 et 100.
4. Une calibration est refusée si la lecture est invalide (ADC < 20 ou > 4075) ; l'indice est invalide si l'écart sec/humide est inférieur à 200.
5. Valeurs par défaut du projet : sec = 3170, humide = 668.

## Règles de fonctionnement

- **AUTO** : sol sec, LED verte (pompe) ; température élevée, LED jaune (ventilation).
  Hystérésis : pompe ON si indice < seuil, OFF si indice ≥ seuil + 10 ; ventilation ON si T > seuil, OFF si T ≤ seuil − 2.
- **MANUEL** : les deux LED sont commandées indépendamment.
- Au démarrage, les LED sont éteintes jusqu'aux premières mesures valides.
- Une mesure invalide éteint la LED concernée en AUTO.
- Perte MQTT : l'AUTO continue en local ; l'état est republié à la reconnexion.
- Le dashboard n'affiche que les états **confirmés** par l'ESP32 (`/state`).

## Limites de la simulation

- BMP180 simulé à la place du BMP280, absent de Wokwi (même rôle, registres différents).
- Sonde de sol simulée par un potentiomètre.
- Température et pression constantes en simulation.
- La mémoire NVS repart vide à chaque lancement sous Wokwi : la calibration n'est pas conservée entre deux simulations, d'où les valeurs par défaut.
- Aucun essai n'a été fait sur le matériel réel.
## Bus CAN et Boucles HVIL
  - GND
  - CAN_H
  - CAN_L
  - +5V
  - +24V
  - HVIL_ALL (+24V)
  - HVIL_MOTOR (+24V)

## Tous les PCBs avec STM32 (numéros 1 à 8)
- **Cockpit (1)**
  
  - Alimentation (incluant un diviseur de tension et une diode Zener)
  - STM32G474RBT6 (et régulation de l'alimentation)
  - Connexion pour la programmation
  - TJA1050T (CAN transceiver)
  - Connecteur pour réseau CAN
  - X49SM8MSD2SC (Oscillateur pour bus CAN; à déterminer)
  - Fusible(s)
  - Plans GND et Vcc
  - Trous de montage (emplacement à déterminer avec l'équipe de structure)
  - **DELs :**
    - 1 DEL par périphérique connecté
    - 1 DEL pour l'état du STM32
    - 1 DEL pour l'alimentation
  - **Boutons :**
    - Switch et multiplexeur pour programmation (si nécessaire)
    - Bouton pour reset la flash (à déterminer)
    - Bouton pour reset le programme (à déterminer)
  - 3 entrées GPIO (boutons)
  - 3 sorties GPIO (DEL d'état)

## Contrôleurs de Fuel Cell (2 et 3)
- Batteries (4 et 5)
- Hydrogène (6)
- DC-DC (7)
- Haute puissance (8)

### Relais et Connecteurs
- 1 relais (voir plus si précharge nécessaire)
- Entrée pour câble des contrôleurs (USB ou UART - à déterminer)
- Connecteur pour capteur de température (pas de JST PH, mais choisir un connecteur unique pour tous les capteurs de température sur le bateau)
- LTC2944 (Battery Gauge)
- Connecteur pour capteur de température (voir Contrôleurs de Fuel Cells)
- EEPROM ou autre forme de mémoire morte effaçable
- Relais pour couper la batterie (test sans LOAD / Open Circuit Voltage)
- Résistance shunt
- Connecteur pour fils de la batterie (ring terminal ou log terminal)
- 2 connecteurs pour manomètres (3 pins)
- 2 relais pour les actuateurs des valves
- 2 connecteurs pour les actuateurs des valves (6 pins)
- 2 connecteurs pour capteurs de température (voir Contrôleurs de Fuel Cells)
- 2 relais pour contacteurs
- Connecteur vers réseau CAN pour DC-DC
- Convertisseur 24V à 12V
- 1 entrée GPIO (DMS)
- 1 relais pour contacteur (connecté directement au DMS)

## Écran (Raspberry Pi) (9)
- Télémétrie (10)
- Connecteur GPIO pour Raspberry Pi
- Alimentation Raspberry Pi
- MCP2515T-I (CAN controller)
- TJA1050T (CAN transceiver)
- X49SM8MSD2SC (Oscillateur pour bus CAN; à déterminer)
- Connecteur vers réseau CAN

## Remarque
- Rien pour cette année.

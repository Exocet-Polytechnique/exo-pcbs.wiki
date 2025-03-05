## Bus CAN et Boucles HVIL
  - [ ] GND
  - [ ] CAN_H
  - [ ] CAN_L
  - [ ] +5V
  - [ ] +24V
  - [ ] HVIL_ALL (+24V)
  - [ ] HVIL_MOTOR (+24V)

## Tous les PCBs avec STM32 (numéros 1 à 8)
  - [x] Alimentation (incluant un diviseur de tension et une diode Zener)
  - [x] STM32G474RBT6 (et régulation de l'alimentation)
  - [x] Connexion pour la programmation
  - [x] CAN Transceiver (SN65HVD230DR)
  - [x] Network Connector (M12)
  - [x] HSE Oscillator (X49SM8MSD2SC)
  - [x] Fusible(s)
  - [ ] Plans GND et Vcc
  - [x] Trous de montage (emplacement à déterminer avec l'équipe de structure)
  - [ ] **DELs :**
    - [ ] 1 DEL par périphérique connecté
    - [x] 1 DEL pour l'état du STM32
    - [x] 1 DEL pour l'alimentation
  - [x] **Boutons :**
    - [x] Bouton pour reset le programme (à déterminer)
  

## Cockpit (1)
  - [ ] 3 entrées GPIO (boutons)
  - [ ] 3 sorties GPIO (DEL d'état)

## Contrôleurs de Fuel Cell (2 et 3)
  - [ ] 1 relai (voir plus si precharge nécessaire)
  - [ ] Entrée pour câble des contrôleurs (USB ou UART - à déterminer)
  - [ ] Connecteur pour capteur température (pas les JST PH, mais choisir un connecteur unique
pour tous les capteurs de température sur le bateau)

## Batteries (4 et 5)
  - [ ] LTC2944 (battery gauge)
  - [ ] Connecteur pour capteur de température (voir Contrôleurs de Fuel Cells)
  - [ ] EEPROM ou autre forme de mémoire morte effaçable
  - [ ] Relai pour couper la batterie (test sans LOAD / Open Circuit Voltage)
  - [ ] Résistance shunt
  - [ ] Connecteur pour fils de la batterie (ring terminal ou log terminal)

## Hydrogène (6)
  - [ ] 2 connecteur pour manomètres (3 pins)
  - [ ] 2 relais pour les actuateurs des valves
  - [ ] 2 connecteurs pour les actuateurs des valves (6 pins)
  - [ ] 2 connecteurs pour capteur de température (voir Contrôleurs de Fuel Cells)

## DC-DC (7)
  - [ ] 2 relais pour contacteurs
  - [ ] Connecteur vers réseau CAN pour DC-DC
  - [ ] Convertisseur 24V à 12V

## Haute puissance (8)
  - [ ] 1 entrée GPIO (DMS)
  - [ ] 1 relai pour contacteur (connecté directement au DMS)

## Écran (Raspberry Pi) (9)
  - [ ] Connecteur GPIO RPi
  - [ ] Alimentation RPi
  - [ ] MCP2515T-I (CAN controller)
  - [ ] TJA1050T (CAN tranceiver)
  - [ ] X49SM8MSD2SC (Oscillateur pour bus CAN; à déterminer)
  - [ ] Connecteur vers réseau CAN

## Télémétrie (10)
  - Rien pour cette année

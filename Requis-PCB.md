# Schéma général
![schema general](images/requis_pcbs.png)

# Connexion réseau (bus CAN + entrée puissance PCBs)
- GND
- CAN_H
- CAN_L
- +5V
- +24V

# Tous les PCBs avec STM32 (PCB01 à PCB04)

Les éléments suivants sont inclus dans le template:
- [x] Alimentation (incluant un diviseur de tension et une diode Zener)
- [x] STM32G474RBT6 (et régulation de l'alimentation)
- [x] Connexion pour la programmation
- [x] CAN Transceiver (SN65HVD230DR)
- [x] Network Connector (Molex SPOX)
- [x] HSE Oscillator (X49SM8MSD2SC)
- [x] Fuse
- [x] Plans GND et Vcc
- [x] Trous de montage
- [x] **DELs :**
    - [x] 1 DEL pour l'état du STM32 (jaune)
    - [x] 1 DEL pour l'alimentation (vert)
- [x] Bouton _RESET_

## Cockpit (PCB01)
> Liens: [page wiki](https://github.com/Exocet-Polytechnique/exo-pcbs/wiki/PCB01-%E2%80%90-Cockpit), [issue](https://github.com/Exocet-Polytechnique/exo-pcbs/issues/6)
- [x] 3 entrées GPIO (boutons)
- [x] 3 sorties GPIO (DEL d'état)

## Plaque H2 (PCB02)
> Liens: [page wiki](https://github.com/Exocet-Polytechnique/exo-pcbs/wiki/PCB02-%E2%80%90-Plaque-H2), [issue](https://github.com/Exocet-Polytechnique/exo-pcbs/issues/9)
- [ ] 2 connecteurs pour manomètres (4 pins)
- [ ] 3 connecteurs pour les actuateurs des valves (6 pins)
- [ ] 3 DELs pour l'état des actuateurs des valves (couleur au choix)
- [ ] 3 MOSFETs pour les actuateurs des valves
- [ ] 3 connecteurs pour capteur de température (voir Contrôleurs de Fuel Cells)

## Batteries de télémétrie (PCB03)
> Liens: [page wiki](https://github.com/Exocet-Polytechnique/exo-pcbs/wiki/PCB03-%E2%80%90-Batteries-de-t%C3%A9l%C3%A9m%C3%A9trie), [issue](https://github.com/Exocet-Polytechnique/exo-pcbs/issues/8)
- [x] 1 LTC2944 (*battery gauge*)
- [x] 1 Connecteur pour capteur de température: JST PH 3 pin (réutiliser celui de l'an dernier étant donné qu'ils sont déjà assemblés sur les capteurs)
- [ ] 1 EEPROM ou autre forme de mémoire morte ré-écrivable
- [ ] 1 MOSFET pour couper la batterie (test sans *LOAD* / *Open Circuit Voltage*)
- [ ] 1 Résistance *shunt* (Faire une estimation du courant et calculer comme indiqué dans la [datasheet du LTC2944](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/PCB%20Components/Battery%20Gauge%20-%20LTC2944/[2944fa.pdf](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/PCB%20Components/Battery%20Gauge%20-%20LTC2944/2944fa.pdf?csf=1&web=1&e=uJHkBk)?csf=1&web=1&e=uJHkBk))
- [ ] 2 Connecteurs pour fils de la batterie (*ring terminal* ou *log terminal*)
- [ ] 1 _Regulator_ pour convertir le 24V de la batterie en 5V (c'est ce PCB qui va alimenter les autres à travers les connexions GND/24V/5V du connecteur du bus CAN)

## Contrôle puissance (PCB04)
> Liens: [page wiki](https://github.com/Exocet-Polytechnique/exo-pcbs/wiki/PCB04-%E2%80%90-Contr%C3%B4le-puissance), [issue](https://github.com/Exocet-Polytechnique/exo-pcbs/issues/11)
### Contrôleurs de _fuel cell_ (on n'utilisera que la moitié pour l'instant)
- [ ] 2 Connecteurs UART (_?_ pins) pour les contrôleurs de FC
- [ ] 2 Connecteurs pour capteurs de température (JST PH 3 pin)
- [ ] 2 Circuits de MOSFET pour contrôle du BOP
### DC-DC
- [ ] 1 Connecteur 6 pins pour DC-DC
- [ ] 1 Régulateur 24V à 12V
- [ ] 1 Circuit MOSFET pour le contrôle du signal _nWakeup_
- [ ] 1 Connecteur pour capteur de température (JST PH 3 pin)
- [ ] 1 Circuit MOSFET pour contrôler la sortie des _fuel cells_
### Batterie
- [ ] 1 LTC2944
- [ ] 1 Connecteur pour capteur de température (JST PH 3 pin)
- [ ] 1 EEPROM ou autre mémoire morte
- [ ] 1 Connecteur deux pins pour la _shunt_ (externe)
- [ ] 1 voir 2 Circuits MOSFET pour le contrôle de la batterie
### Moteur
- [ ] 1 Connecteurs 3 pins pour lire le levier de vitesse (ADC)
- [ ] 1 Circuits MOSFETs pour contrôler l'entrée en puissance du moteur
- [ ] 1 Pull-Down et autres circuits pour la boucle HVIL

# Extensions de _boards_ (HAT)

## Raspberry Pi (écran) (HAT01)
> Liens: [issue](https://github.com/Exocet-Polytechnique/exo-pcbs/issues/12)
- [ ] Connecteur GPIO RPi (voir [Exospine V2](https://github.com/Exocet-Polytechnique/ExospineV2))
- [ ] Alimentation RPi
- [ ] MCP2515T-I (CAN controller)
- [ ] TJA1050T (CAN tranceiver)
- [ ] X49SM8MSD2SC (Oscillateur pour bus CAN; à déterminer)
- [ ] Connecteur vers réseau CAN

## Arduino MKR (télémétrie) (HAT02)
- Rien pour cette année

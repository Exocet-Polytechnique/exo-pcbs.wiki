# Pièces à trouver
- [x] LTC2944 (*battery gauge*)
- [ ] Connecteur pour capteur de température: JST PH 3 pin (réutiliser celui de l'an dernier étant donné qu'ils sont déjà assemblés sur les capteurs)
- [ ] EEPROM ou autre forme de mémoire morte ré-écrivable
- [ ] ~~Relai~~ MOSFET ou [TI eFuse](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Documentation%20et%20recherche/app_report-TI-bidirectional_mosfet_switch.pdf?csf=1&web=1&e=psDGNh) pour couper la batterie (test sans *LOAD* / *Open Circuit Voltage*)
- [ ] Résistance *shunt* (Faire une estimation du courant et calculer comme indiqué dans la [datasheet du LTC2944](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/PCB%20Components/Battery%20Gauge%20-%20LTC2944/[2944fa.pdf](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/PCB%20Components/Battery%20Gauge%20-%20LTC2944/2944fa.pdf?csf=1&web=1&e=uJHkBk)?csf=1&web=1&e=uJHkBk))
- [ ] Connecteur pour fils de la batterie (*ring terminal* ou *log terminal*)
- [ ] _Regulator_ pour convertir le 24V de la batterie en 5V (c'est ce PCB qui va alimenter les autres à travers les connexions GND/24V/5V du connecteur du bus CAN)

# Calculs
## 1. Courant moyen et max dans le réseau
| Composant    | Quantité | Moyen  | Peak   | Total (moy) | Total (peak) | Alimentation |
| ------------ | -------- | ------ | ------ | ----------- | ------------ | ------------ |
| STM32G474    | 4        | 70 mA  | 130 mA | 280 mA      | 520 mA       | 5 V (3.3 v)  |
| RPi 4B       | 1        | 3 A    | 4 A    | 3 A         | 4 A          | 5 V          |
| Ard. MKR     | 1        | 100 mA | 140 mA | 100 mA      | 140 mA       | 5 V          |
| Écran        | 1        | 1.5 A  | 2 A    | 1.5 A       | 2 A          | 5 V          |
| Manomètres   | 2        | 20 mA  | 40 mA  | 40 mA       | 80 mA        | 24 V         |
| Actuateurs   | 3        | 50 mA  | 300 mA | 150 mA      | 900 mA       | 24 V         |
| DC-DC        | 1        | 1 A    | 2 A    | 1 A         | 2 A          | 24 V (12 V)  |
| Autres       | N/A      |        |        | 2 A         | 3 A          | 5 V          |
| Grand tot.   |          |        |        | 8.07 A      | 12.64 A      |              |

Sources:
- STM32G474: [datasheet](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/PCB%20Components/Microcontroller%20-%20STM32G474RBT6%20-%20STMicroelectronics/stm32g474rb%20series%20-%20Datasheet.pdf?csf=1&web=1&e=gmXtUn)
- RPi 4B: [datasheet](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/Electric%20System%20Components/Display%20Controller%20-%20Raspberry%20Pi%204B/raspberry-pi-4b-datasheet.pdf?csf=1&web=1&e=S28bil)
- Arduino MKR: [tech specs](https://docs.arduino.cc/hardware/mkr-nb-1500/#tech-specs)
- Écran: selon la [page produit](https://www.waveshare.com/5inch-hdmi-lcd-g.htm) on peut l'alimenter directement avec le Pi. Par expérience on a du mal à croire ça donc le courant a été estimé à 1.5 A (moy) / 2 A (max).
- Manomètres: [product sheet](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/Sensors/Pressure%20Sensors%20(manom%C3%A8tres)/[ms-02-225.pdf](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/Sensors/Pressure%20Sensors%20(manom%C3%A8tres)/ms-02-225.pdf?csf=1&web=1&e=iqfguc)?csf=1&web=1&e=iqfguc)
- Actuateurs: [datasheet](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/Electric%20System%20Components/Actuators%20Hanbay/Manual%20R-Series%20Hanbay%20%5BUser_Manual_RDx-S-xxxPx-ver10.2_Ball_Valve_FailSafe%5D.pdf?csf=1&web=1&e=CNJuQF). La valeur max de 3 A est très élevée, mais représente surement un _peak_. Comme ces _peaks_ seront de très courte durée, il ne sont pas une valeur très réaliste du courant max. Ainsi, une valeur de 300 mA a été considérée ici.
- DC-DC: [user manual](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/Electric%20System%20Components/DC-DC%20Converter/[BLV_106_01_MUT_02.pdf](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/Electric%20System%20Components/DC-DC%20Converter/BLV_106_01_MUT_02.pdf?csf=1&web=1&e=pEb1M7)?csf=1&web=1&e=pEb1M7)
- Autres: Estimation de la consommation des capteurs de température, MOSFETs, LTC2944, boutons, DELs, pertes (ex. régulateurs), etc.

## 2. Calcul de la résistance shunt
On prendra ici un courant max de 10A, ce qui représente environ la moyenne entre les courants moyen et _peak_ calculés à la section précédente. Le courant _peak_ ne devrait de toute façon jamais être réellement atteint puisqu'il y a peu de chance que les _peak_ des appareils arrivent tous en même temps. De plus, selon la datasheet, la chute de tension aux bornes de la résistance _shunt_ peut augmenter légèrement, même si cela réduira la précision des mesures.

Ainsi, on peut calculer la valeur de la résistance _shunt_ comme suit (voir section _Choosing Rsense_) de la [datasheet du LTC2944](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/PCB%20Components/Battery%20Gauge%20-%20LTC2944/[2944fa.pdf](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/PCB%20Components/Battery%20Gauge%20-%20LTC2944/2944fa.pdf?csf=1&web=1&e=1OU3Xb)?csf=1&web=1&e=1OU3Xb):

$$
R_{shunt} \le \frac{50 mV}{I_{max}} = \frac{50 mV}{10 A} = 5 m\Omega
$$

Ainsi, on peut prendre une résistance shunt de $5 m\Omega$ ou moins.

# Adresses I2C
| nom                     | adresse (7 bits) |
| ----------------------- | ---------------- |
| LTC2944 (battery gauge) | `0b1100100`      |
| M24C02-W (EEPROM)       | `0b1010000`      |

# BOM
| nom     | quantité | footprint      | lien JLCPCB |
| ------- | -------- | -------------- | ----------- |
| LTC2944 | 1        | DFN-8-EP (3x3) | [C683669](https://jlcpcb.com/partdetail/AnalogDevices-LTC2944CDDPBF/C683669) (à vérifier) |

# Composantes et connexions
## Battery Gauge - LTC2944 
### Circuiterie
> Pin Functions, Datasheet, page 6
>> <img src="https://github.com/user-attachments/assets/814718a1-ac06-42cb-9437-712efa33fdc6" />
> Typical Application, Datasheet, page 1
>> <img src="https://github.com/user-attachments/assets/060951f8-8c50-47cb-9194-0920718bae29" />
> Pin Configuration, Datasheet, page 2
>> <img src="https://github.com/user-attachments/assets/c5391529-3770-48c4-a807-31795c5032b7" />

## DC-DC Buck Converter 24V-5V - TPSM86837
### Circuiterie
> Simplified Schematic, Datasheet, page 1
>> <img src="https://github.com/user-attachments/assets/519efba7-415a-424b-8c65-649eda0b6fb3" />
> Typical Application, Application and Implementation, Datasheet, page 19
>> <img src="https://github.com/user-attachments/assets/f1b251f0-cac1-4390-aac6-d9555de099d2" />

## EEPROM - M24C02-WMN6TP
### Choix de l'adresse I2C
L'adresse par défaut a été choisie en connectant E0, E1 et E2 au ground.
> Signal description, Chip Enable (E2, E1, E0), Datasheet, page 7
>> <img src="https://github.com/user-attachments/assets/2eb8b2d4-2a00-4768-a942-55e6a9a5711d" />
> Device addressing, Table 2. Device select code, Datasheet, page 12
>> <img src="https://github.com/user-attachments/assets/322a06b6-7da5-47f5-93d6-393ff4dd355b" />
### Contrôle de l'écriture du EEPROM (Write Control)
> Signal description, Write Control, Datasheet, page 7
>> <img src="https://github.com/user-attachments/assets/80fd72c4-a8f4-4d20-b330-d6d862ff5951" />
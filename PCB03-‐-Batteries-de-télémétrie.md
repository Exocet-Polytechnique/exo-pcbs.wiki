# Pièces à trouver
- [x] LTC2944 (*battery gauge*)
- [x] Connecteur pour capteur de température: JST PH 3 pin (réutiliser celui de l'an dernier étant donné qu'ils sont déjà assemblés sur les capteurs)
- [ ] EEPROM ou autre forme de mémoire morte ré-écrivable
- [ ] ~~Relai~~ MOSFET ou [TI eFuse](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Documentation%20et%20recherche/app_report-TI-bidirectional_mosfet_switch.pdf?csf=1&web=1&e=psDGNh) pour couper la batterie (test sans *LOAD* / *Open Circuit Voltage*)
- [ ] Résistance *shunt* (Faire une estimation du courant et calculer comme indiqué dans la [datasheet du LTC2944](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/PCB%20Components/Battery%20Gauge%20-%20LTC2944/[2944fa.pdf](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/PCB%20Components/Battery%20Gauge%20-%20LTC2944/2944fa.pdf?csf=1&web=1&e=uJHkBk)?csf=1&web=1&e=uJHkBk))
- [ ] Connecteur pour fils de la batterie (*ring terminal* ou *log terminal*)
- [ ] _Regulator_ pour convertir le 24V de la batterie en 5V (c'est ce PCB qui va alimenter les autres à travers les connexions GND/24V/5V du connecteur du bus CAN)

# Calculs

# BOM
| nom     | quantité | footprint      | lien JLCPCB |
| ------- | -------- | -------------- | ----------- |
| LTC2944 | 1        | DFN-8-EP (3x3) | [C683669](https://jlcpcb.com/partdetail/AnalogDevices-LTC2944CDDPBF/C683669) (à vérifier) |

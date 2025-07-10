# Pièces à trouver
## Contrôleurs de _fuel cell_ (on n'utilisera que la moitié pour l'instant)
- [ ] 2 Connecteurs UART (_?_ pins) pour les contrôleurs de FC
- [ ] 2 Connecteurs pour capteurs de température (JST PH 3 pin)
- [ ] 2 Circuits de MOSFET pour contrôle du BOP
## DC-DC
- [ ] 1 Connecteur 6 pins pour DC-DC
- [ ] 1 Régulateur 24V à 12V
- [ ] 1 Circuit MOSFET pour le contrôle du signal _nWakeup_
- [ ] 1 Connecteur pour capteur de température (JST PH 3 pin)
- [ ] 1 Circuit MOSFET pour contrôler la sortie des _fuel cells_
## Batterie
- [x] 1 LTC2944
- [ ] 1 Connecteur pour capteur de température (JST PH 3 pin)
- [ ] 1 EEPROM ou autre mémoire morte
- [ ] 1 Connecteur deux pins pour la _shunt_ (externe)
- [ ] 1 voir 2 Circuits MOSFET pour le contrôle de la batterie
## Moteur
- [ ] 1 Connecteurs 3 pins pour lire le levier de vitesse (ADC)
- [ ] 1 Circuits MOSFETs pour contrôler l'entrée en puissance du moteur
- [ ] 1 Pull-Down et autres circuits pour la boucle HVIL

# Calculs

# BOM
| nom     | quantité | footprint      | lien JLCPCB |
| ------- | -------- | -------------- | ----------- |
| LTC2944 | 1        | DFN-8-EP (3x3) | [C683669](https://jlcpcb.com/partdetail/AnalogDevices-LTC2944CDDPBF/C683669) (à vérifier) |
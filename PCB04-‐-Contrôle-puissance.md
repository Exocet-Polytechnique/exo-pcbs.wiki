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

# Recherche
## 19/07/2025 sur les transistors à utiliser pour le système de puissance et les circuits de contrôle:
### Types de transistors
- Rares sont les _Power MOSFET_ avec les caractéristiques qu'il nous faut pour **à la fois** 100A et 48V
- Opter plutôt pour un IGBT et le considérer comme un MOSFET (avec une diode entre source et drain)
- Les IGBT p-types semblent très rares, il faut donc faire un high-side switch avec des IGBT N-Type, avec la source du côté avec la plus basse tension. Rappel: pour un n-type, la diode parasite laisse passer le courant de la source au drain.

### Circuit de transistors de puissance:
- Il faut mettre deux transistors _back-to-back_ pour contrôler la direction du courant (sinon la diode parasite laisse toujours passer dans un sens)
- Pour des transistors _n-type_, les deux sources sont connectées

### Circuit de contrôle:
- On peut utiliser un _high-side n-type gate driver_ pour contrôler le transistors. Quelques exemples:
  - [LM74502 de TI](https://www.ti.com/lit/ds/symlink/lm74502.pdf?ts=1752912255299): +65V source/drain, exemple avec _back-to-back_ n-type;
  - [AUIR3241S de infineon](https://www.infineon.com/assets/row/public/documents/10/49/infineon-auir3241str-ds-en.pdf): charactéristiques similaires au LM74502
  - [LTC7000A de Analog](https://www.analog.com/media/en/technical-documentation/data-sheets/ltc7000a.pdf): jusqu'à +150V source/drain, pas sur qu'on puisse l'utiliser en _back-to-back_ (mais ils le mentionnent...), vient avec un current sense.
- Éventuellement, il faudrait peut-être considérer aussi l'isolation des MOSFETs avec le reste du circuit


# BOM
| nom     | quantité | footprint      | lien JLCPCB |
| ------- | -------- | -------------- | ----------- |
| LTC2944 | 1        | DFN-8-EP (3x3) | [C683669](https://jlcpcb.com/partdetail/AnalogDevices-LTC2944CDDPBF/C683669) (à vérifier) |
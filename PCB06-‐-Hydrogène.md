# Manomètres (x 2)
- [ ] Connecteur 4 pins (JLCPCB: )
- [x] Voltage Divider (voir https://github.com/Exocet-Polytechnique/exo-electrical/tree/test-hydrogene)

# Actuateurs (x 3)
- [ ] Connecteur 6 pins (proposition: https://www.digikey.ca/en/products/detail/molex/0010844062/134538, JLCPCB: )

![image](https://github.com/user-attachments/assets/7e53188e-783e-4f0f-a8f1-db87fd17ca9a)
- [ ] Remplacer les relais par des MOSFET

Voir schéma pour les tests à l'hydrogène

# Capteurs de température (x 3)
Voir [la datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/DS18B20.pdf), figure 3. Voir [exemple STM32](https://deepbluembedded.com/stm32-1-wire-one-wire-protocol-ds18b20-code-example/):
> STM32 UART (single-wire mode)

- [ ] Il faut utiliser une pin UART du STM32 qui supporte le single-wire mode. Voir datasheet.

Schéma de l'an dernier (on ne les branchera pas en parallèle cette année, plutôt 1 pin/capteur)
![image](https://github.com/user-attachments/assets/8fd004c7-a5a3-499c-b4f9-7b77bc77503a)

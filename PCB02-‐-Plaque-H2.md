# Manomètres (x 2)
- [x] Connecteur 4 pins (JLCPCB: [C160750](https://jlcpcb.com/partdetail/Jst-BH4P_VH_1_LF_SN/C160750))
- [x] Voltage Divider (voir https://github.com/Exocet-Polytechnique/exo-electrical/tree/test-hydrogene)

# Actuateurs (x 3)
- [x] Connecteur 6 pins (proposition: https://www.digikey.ca/en/products/detail/molex/0010844062/134538, JLCPCB: [C200714](https://jlcpcb.com/partdetail/TeConnectivity-3504311/C200714))

![image](https://github.com/user-attachments/assets/7e53188e-783e-4f0f-a8f1-db87fd17ca9a)
- [ ] Remplacer les relais par des MOSFET

Voir schéma pour les tests à l'hydrogène

# Capteurs de température (x 3)
Voir [la datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/DS18B20.pdf), figure 3. Voir [exemple STM32](https://deepbluembedded.com/stm32-1-wire-one-wire-protocol-ds18b20-code-example/):
> STM32 UART (single-wire mode)

- [ ] ~~Il faut utiliser une pin UART du STM32 qui supporte le single-wire mode. Voir datasheet.~~
- Les connecteurs de température peuvent se brancher à n'importe quel GPIO et peuvent être en parallèle sur le même ou chacun sur un GPIO séparé.
- Ajouter une résistance pull-up de 4.7k pour chaque bus de signal

Schéma de l'an dernier (idéalement les brancher sur des pins séparées si possible cette année):
![image](https://github.com/user-attachments/assets/8fd004c7-a5a3-499c-b4f9-7b77bc77503a)

# Mosfets (x 2)
- [x] Nmos (JLCPCB: [C2590](https://jlcpcb.com/partdetail/InfineonTechnologies-IRLML2803TRPBF/C2590))
- [x] Pmos (JLCPCB: [C2591](https://jlcpcb.com/partdetail/InfineonTechnologies-IRLML5103TRPBF/C2591))

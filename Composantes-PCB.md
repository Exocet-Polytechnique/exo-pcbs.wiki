# CAN Transceiver - SN65HVD230DR - Texas Instruments
## Operating Mode: Slope Control
>> ### LD39050PU33R Datasheet, section _OPERATING MODES - Slope Control_ & table 6. _TRANSCEIVER MODES (SN65HVD230, SN65HVD231)_
>> ![Table 6. TRANSCEIVER MODES (SN65HVD230, SN65HVD231)](https://github.com/user-attachments/assets/8de78d96-8681-4a6c-b525-ca31c8f9a914)
>
>> ### [Waveshare SN65HVD230 CAN Board](https://www.waveshare.com/wiki/SN65HVD230_CAN_Board)
>> ![Waveshare SN65HVD230 CAN Board](https://github.com/user-attachments/assets/374610a1-3049-40c5-be19-a74569a96790)



# HSE Oscillator 8MHz - X49SM8MSD2SC (High-Speed External)

## Valeur des condensateurs de l'oscillateur

![AN2867 - Guidelines for oscillator design on STM8AF-AL-S and STM32 MCUs-MPUs](https://github.com/user-attachments/assets/2fa018cc-c2d4-456b-a7b7-9c696e1baa51)

- $R_{Ext}$ : Généralement non-utilisé
- $C_{stray} = 5pF$ : _Stray capacitance_ du STM32 et du PCB
- $C_{load} = 20pF$ : _Load capacitance_ de l'oscillateur
- $C_{L} = C_{L1} = C_{L2}$ : Valeur des condensateur externes

$$
C_{load} = \frac{C_{L1} * C_{L2}}{C_{L1} + C_{L2}} + C_s \Rightarrow C_{L} = 2 * (C_{load} - C_{stray})
$$
$$
C_{L} = 2 * (20 pF - 5 pF)
$$
$$
C_{L} = 30 pF
$$

# LEDs

## Green LED - KT-0805G
> ### KT-0805G Datasheet
> - LED forward voltage (min): 2.8V
> - LED forward voltage (max): 2.9V
> - LED forward voltage (typical): 2.9V
> - LED forward current (max continuous): 20mA (max brightness)
> - LED forward current (max peak): 100mA
- Target current: 5mA (25% brightness)
- Resistor value: $R = \frac{V_{source} - V_{LED}}{I} = \frac{3.3\text{V} - 2.9\text{V}}{0.005\text{A}} = 80 \Omega$

## Yellow LED - KT-0805Y
> ### KT-0805Y Datasheet
> - LED forward voltage (min): 2.0V
> - LED forward voltage (max): 2.2V
> - LED forward voltage (typical): 2.1V
> - LED forward current (max continuous): 20mA (max brightness)
> - LED forward current (max peak): 100mA
- Target current: 5mA (25% brightness)
- Resistor value: $R = \frac{V_{source} - V_{LED}}{I} = \frac{3.3\text{V} - 2.1\text{V}}{0.005\text{A}} = 240 \Omega$


### Choix de la résistance des LED d'Alimentation et d'État
$$
R = \frac{V_{in} - V_{LED}}{I_{LED}}
$$
$$
R = \frac{5V - 2V}{0.02 \text{A}}
$$
$$
R = 150 \Omega
$$

### Choix de la résistance des LED des périphériques (bleues)
$$
R = \frac{V_{in} - V_{LED}}{I_{LED}}
$$
$$
R = \frac{5V - 3.05V}{0.02 \text{A}}
$$
$$
R = 97.5 \Omega
$$

# Microcontroller - STM32G474RBT6 - STMicroelectronics
## Reset
>> ### STM32G474RBT6 Datasheet, section 5.3.15
>> ![image](https://github.com/user-attachments/assets/f055e28b-7c94-4ed4-84cb-6c7e77f858f3)  
>
>> ### NUCLEO-G474RE Schematic, page 3
>> ![image](https://github.com/user-attachments/assets/ec6b5413-c160-4954-aa89-2da2157e243c)



# STLINK-V3MINIE Connection
La connection sur le PCB est un effet mirroir de la connection sur le STLINK-V3MINIE (_Pads for BTB connector (CN2)_). Un adaptateur femelle-femelle doit être utilisée pour connecter le PCB et le STLINK-V3MINIE.
>> ### STLINK-V3MINIE User Manual, page 7
>> ![image](https://github.com/user-attachments/assets/94e3eef0-61fb-4a9d-987c-4c211c731d39)
## ST-LINK Connection
>> ### NUCLEO-G474RE Schematic, page 7
>> ![image](https://github.com/user-attachments/assets/8ff83b58-8deb-457a-bd6a-d7ea153ad4cc)
>
>> ### NUCLEO-G474RE Schematic, page 2
>> ![image](https://github.com/user-attachments/assets/c1c5ad3a-43d3-471f-9a60-c3d8cbd54c22)






# Voltage Regulator 3.3V-5V - LD39050PU33R - STMicroelectronics
>> ### NUCLEO-G474RE Schematic, page 6
>> ![image](https://github.com/user-attachments/assets/b14462ef-b74c-4576-9d70-adb724845334)

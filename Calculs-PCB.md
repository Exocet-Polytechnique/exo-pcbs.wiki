## Calculs pour le template des PCB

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

# High-speed external (HSE) oscillator

![image](https://github.com/user-attachments/assets/2fa018cc-c2d4-456b-a7b7-9c696e1baa51)

_AN2867 - Guidelines for oscillator design on STM8AF-AL-S and STM32 MCUs-MPUs_


### Choix des condensateurs de l'oscillateur
$$
C_{L} = 2 * (C_{load} - C_{stray})
$$
$$
C_{L} = 2 * (20 pF - 5 pF)
$$
$$
C_{L} = 30 pF
$$
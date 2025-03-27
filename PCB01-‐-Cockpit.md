Fichiers actuellement sur la branche [`cockpit-pcb`](https://github.com/Exocet-Polytechnique/exo-pcbs/tree/cockpit-pcb).

Une partie des informations sont copiées de la branche de [Gabriel](https://github.com/Exocet-Polytechnique/exo-pcbs/tree/gabriel).

# Connecteurs pour bouton
> On va utiliser les pins du STM32 en mode _pull-down_

Connecteur utilisé: **JST ZH** (JLCPCB: [C163033](https://jlcpcb.com/partdetail/Jst-B2B_ZR_3_4_LF_SN/C163033) - le numéro de modèle est ZR, mais le type de connecteur est bien ZH)

# Connecteurs et résistances pour DEL
> On considérera une [DEL 5mm](https://www.ttelectronics.com/TTElectronics/media/ProductFiles/Datasheet/OVLFx3C7.pdf) (voir p. 2)

Pour une DEL verte (en considérant la tension minimale et un courant de 20mA),

$$
R = \frac{3.3 - V_F}{I_F} = \frac{3.3 - 2.6}{0.02} = 35\ \Omega
$$

Pour une DEL rouge (en considérant la tension typique à 20mA, mais un courant plus élevé pour augmenter la luminosité),

$$
R = \frac{3.3 - V_F}{I_F} = \frac{3.3 - 2.0}{0.03} \approx 43.3\ \Omega
$$

Pour que les connecteurs soient interchangeable, on choisira une résistance de valeur standard près ces deux valeurs. En filtrant les valeurs possibles entre 30 $\Omega$ et 43 $\Omega$ et considérant les _basic parts_ uniquement, j'ai choisi la [C23140](https://jlcpcb.com/partdetail/23867-0603WAF330JT5E/C23140) de 33 $\Omega$.

Connecteur: **JST PH** (JLCPCB: [C131337](https://jlcpcb.com/partdetail/Jst-B2B_PH_K_S_LF_SN/C131337)) car nous avons déjà un kit pour assembler des fils avec ce connecteur.
Le Raspberry Pi sera connecté à un écran via le port micro HDMI 1. Le hat permet de se connecter au réseau CAN.

# 1. Convertisseur DC-DC (24V -> 5V)
Voir document de calculs sur le drive d'Exocet (`/2-Embarqué/Projets/HAT01 - Raspberry Pi`)

# 2. MCP2515 (CAN -> SPI) et SN65HVD230 (Transceiver)
- Voir schéma d'un hat CAN pour raspberry pi similaire: https://files.waveshare.com/upload/1/1d/RS485_CAN_HAT_Schematic.pdf
- Voir le _AN4794_ de Microchip: https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ApplicationNotes/ApplicationNotes/AN4794-MCP2515-MCP25625-DS00004794.pdf

Pour la pin nRESET du MCP2515, se référer à la section 9.0 de [sa datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP2515-Family-Data-Sheet-DS20001801K.pdf). Les valeurs de R et C on été testées en simulation et permettent de garder la tension sous 0.15 * 3.3 V pendant environ 70 us, ce qui est largement plus que le 2 us recommandé. Les valeurs initiales ont été choisies à partir des valeurs standard _E-series_. Le bouton a été ajouté pour faciliter le déboguage, mais ne devrait pas être nécessaire.

# 3. Dimensions, trous de montage, etc.
Se référer à la documentation du manufacturier pour la conception de _hats_: https://github.com/raspberrypi/hats (en particulier le document `hat-board-mechanical.pdf`).

# 4. Résistances pour les DEL
D'expérience passée, nous avons remarqué que des résistances de 510 Ohm pour les DEL (alors alimentés par des signaux à 3.3V) étaient trop faibles. Les DEL étaient trop lumineuses et on même fini par cesser de fonctionner. Ainsi, nous avons environ doublé cette valeur pour la DEL jaune (maintenant à 1 kOhm) et environ quadruplé cette valeur pour la DEL verte (maitenant à 2 kOhm), car cette dernière est alimentée par une tension de 5 V.
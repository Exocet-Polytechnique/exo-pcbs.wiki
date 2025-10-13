# Cahier des charges
- [ ] GPS
- [ ] Accéléromètre
- [ ] Gyroscope
- [ ] Boussole

# Liens utiles
- [STM32 Cube](https://www.st.com/en/development-tools/stm32cubeide.html#get-software) pour déterminer les pins du STM32 a utiliser
- [Ancien GPS](https://cdn.sparkfun.com/datasheets/GPS/GP-20U7.pdf) (note: ce GPS prenait environ 2min avant de recevoir un signal et devait être à l'extérieur; autrement il fonctionnait assez bien. L'idéal serait maintenant de l'avoir directement sur le PCB)
- [Ancien IMU](https://www.digikey.com/en/products/detail/dfrobot/SEN0140/6588480) (inclut un accéléromètre, un gyroscope et une boussole; aller voir la datasheet pour des modèles de capteur qu'on pourrait utiliser. IMU = _Intertial Measurement Unit_)
- [Lien vers la branche](https://github.com/Exocet-Polytechnique/exo-pcbs/tree/sensors-pcb): contient les fichiers du projets que vous allez modifier dans le dossier `sensors-pcb`
- [JLCPCB Parts](https://jlcpcb.com/parts/all-electronic-components) pour trouver les composants _surface mount_
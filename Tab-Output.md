The section contains the characteristics associated with the output output quantity.

# Dose factor type
![image](https://github.com/VSZ2020/BremsstrahlungProtection/assets/62175152/c9ef1f83-a7e7-45b9-8e9d-f1094390c26f)

The user can select the type of dosimetric value to be calculated. It can be one of the following values:
- Effective dose;
- Equivalent dose;
- Ambient dose equivalent H*(10);
- Air Kerma;
- Exposure dose;
- Individual dose equivalent Hp(10) (10 mm, for body surface);
- Individual dose equivalent Hp(0.07) (0.07 mm, skin surface).

The fundamental value that is calculated regardless of the selected dose type is the air kerma rate. Dose conversion factors from ICRP Publication 116 are used to convert from kerma in air to effective or equivalent dose. The coefficients from ICRP Publication 74 are used to transfer to the other dosimetric quantities.

# Dose points
Contains a list of dose points at which the dose rate is calculated. 

![image](https://github.com/VSZ2020/BremsstrahlungProtection/assets/62175152/41675f3d-e875-4c1d-ac04-c5e3ecad9136)

The diagrams of dose point locations relative to the source are presented on the page [Geometry schemes](/VSZ2020/BremsstrahlungProtection/wiki/Geometry-schemes). The calculation is performed for each dose point. The number of dose points is unlimited.

# Output parameters
![image](https://github.com/VSZ2020/BremsstrahlungProtection/assets/62175152/e0547bc2-a8b0-43f5-861c-9446e8a433b2)

Contains additional parameters for calculation and output value. 

`Number of decimal places` - limits the number of decimal places for output values.

`Turn off self-absorption` - disables the accounting for self-absorption of bremsstrahlung in the source material.

`Show partial dose rates` - includes display of dose rate for each energy group of quanta of bremsstrahlung.

# Environmental material
![image](https://github.com/VSZ2020/BremsstrahlungProtection/assets/62175152/55b28f3f-5e69-4a7b-85cd-fd5aeae85138)

This function allows to set the environment material, which is then automatically taken into account in the calculation. The material is selected from the drop-down list. Upon changing the selected material, its effective atomic number and density are automatically inserted into the corresponding fields. The user can adjust the density and effective atomic number values of the environmental substance.
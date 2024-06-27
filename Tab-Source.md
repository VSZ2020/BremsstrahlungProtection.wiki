This tab summarizes all parameters of the bremsstrahlung source.

# Radionuclides content
![image](https://github.com/VSZ2020/BremsstrahlungProtection/assets/62175152/6a9f87b5-d513-475f-8746-9a1330387d43)

Contains a list of radionuclides contained in the source material. For each radionuclide the activity is set. The summary activity recorded in the `Total Activity` field is taken into account in calculations.

To add new radionuclide click `Add` button. When mouse hover the radionuclide name, the dropdown list appears to choose other radionuclide.

![image](https://github.com/VSZ2020/BremsstrahlungProtection/assets/62175152/94583439-95df-4e54-8d2d-598ddf98cd20) → 
![image](https://github.com/VSZ2020/BremsstrahlungProtection/assets/62175152/326b02e9-fc14-42f6-829a-21bcfa0794d9)

*The order in which radionuclides are listed is not taken into account in the calculations.*

# Source Geometry
Specifies the source geometry and calculation geometry. 

![image](https://github.com/VSZ2020/BremsstrahlungProtection/assets/62175152/e086d1d2-134b-409f-8670-4570b8c38592)

The drop-down list contains the available calculation geometries:
- [Parallelepiped](/VSZ2020/BremsstrahlungProtection/wiki/Geometry-schemes#parallelepiped);
- [Cylinder Radial](/VSZ2020/BremsstrahlungProtection/wiki/Geometry-schemes#cylinder-radial);
- [Cylinder Axial](/VSZ2020/BremsstrahlungProtection/wiki/Geometry-schemes#cylinder-axial);
- [Point](/VSZ2020/BremsstrahlungProtection/wiki/Geometry-schemes#point).

## Rectangular parallelepiped
Default dimensions of parallelepiped are 10x10x10 cm. Default discreteness is 100x100x100.

![image](https://github.com/VSZ2020/BremsstrahlungProtection/assets/62175152/122bb5f0-ed03-4feb-acec-1486245cf405)

## Cylinder Radial
The cylinder has a radius of 10 cm and a default height of 30 cm. Default discreteness is 100x300x10. The last discreteness value corresponds to the azimuthal angle, the value of which is always equal to 180.

![image](https://github.com/VSZ2020/BremsstrahlungProtection/assets/62175152/8967fde5-18ae-4a14-8f8a-c332212aeaa1)

The irradiation geometry corresponds to the propagation of bremsstrahlung in the radial direction (along the cylinder radius).

## Cylinder Axial
The cylinder has a radius of 10 cm and a default height of 30 cm. Default discreteness is 100x300x10. The last discreteness value corresponds to the azimuthal angle, the value of which is always equal to 180.

![image](https://github.com/VSZ2020/BremsstrahlungProtection/assets/62175152/dcb718d3-9eeb-4387-a41e-c6a2b7c083c0)


## Point
The point source has no dimensions, so the parameter region for it is empty.

# Source Material
Specifies the source material from a list of available materials. When selected, a drop-down list opens. 

![image](https://github.com/VSZ2020/BremsstrahlungProtection/assets/62175152/ed5a5309-99ac-4c49-86e8-3f0c7822358c)

After selection is confirmed, the tabular values of the effective atomic number and density of the material are substituted into the `Zeff` and `Density` fields. `Zeff` and `Density` could be corrected by user.


# Bremsstrahlung
Contains energy-intensity data of bremsstrahlung.

![image](https://github.com/VSZ2020/BremsstrahlungProtection/assets/62175152/51b23d3a-fbd2-4c38-b0d8-115e1c595174)

Before calculation, the spectrum of bremsstrahlung is divided into 10 energy groups. The characteristics of each group are listed in this table. 
- `Energy, MeV` - average energy of group;
- `Yield, Mev/decay` - energy yield of bremsstrahlung evaluated by Wyard equation;
- `Energy Flux, MeV/s` - flux of energy of bremsstrahlung photons evaluated via source total activity;
- `Photons Flux, photon/s` - flux of bremsstrahlung photons evaluated using total activity and average group energy.

`Total Yield, MeV/decay` - summary yield of bremsstrahlung photons calculated with modified Wyard equation.

# Cutoff energy
This field specifies the cutoff energy below which no dose calculation will be performed. The lower threshold is set according to the lower limit of tabular values.

![image](https://github.com/VSZ2020/BremsstrahlungProtection/assets/62175152/2ed4935f-3020-43e2-9b2a-f444f72d8ce2)
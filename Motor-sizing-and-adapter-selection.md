# Motor sizing
### Volume of geneva ring=pi*r^2*h
                         =3.14*(8.9)^2*0.4
                         =99.481cm^3
### Volume of geneva wheel=pi*r^2*h
                          =3.14*(15.2)^2*0.4
                          =290.186cm^3
### Volume of compartments=Volume of side wall+Volume of front wall
                          =12*6*5*4+6*4*5*4
                          =1440+480
                          =1920cm^3
### Total Volume= Volume of geneva ring+Volume of geneva wheel+ Volume of compartments
                = 389.6739+1920
                =2309.6739cm^3
Density of acrylic sheet =1.185g/cm^3
                         =1.185*10^-3kg/cm^3
mass=density*volume
    =1.185*10^-3*2309.6739
    =2736.963*10^-3kg
### Force=mui×mass×accelration due to gravity
         =0.5* 2736.963*10^-3*9.8
         =13.411N
Force in kg=13.411/9.81
           =1.367kg-cm
### Torque =Force*r
           =1.367*5
           =6.835kg-cm
### Multiply by factor of safety 1.5=6.835*1.5
                                    =10.2525 kg-cm
### Therefore the required DC motor is 10rpm
# Adapter selection.
| Devices | Operating voltage | Required current |
|---------|-------------------| ---------------- |
| DC motor|12V| 300mA |
| Arduino mega 2560|5V| 100mA |
| Keypad | 5V | 100mA|
| LCD I2C | 5V | 26mA |
|IR Sensor | 5V | 40mA |
| Servo motor | 5V | 700mA |
| Double channel relay | 5V | 80mA |
### Factor of safety=1.2
### Total current for 12V adapter = 300mA
### Total current for 5V adapter = 1046mA
### Total current for 12V adapter with factor of safety=300*1.2
                                                       =360mA
### Total current for 5V adapter with factor of safety= 1046*1.2
                                                      =1255.2mA
### Therefore the required adapter is 5V with 1255.2mA and 12V with360mA specification.

# Motor Sizing

 Total Mass = m(motor)+m(cards)+m(gear)+m(other Components)

    Force = μmg

    Torque = Force * Radius

    T(max) = Torque * 1.5 (Factor of safety) .(N.m)

    T(max)= T(max)*100/9.8 (in Kg.cm)

To calculate mass we need volume of the components

    Volume of gear = 3623.832 mm^3.

**Calculation of mass :**

1. Mass of the gear = density * volume = 4.4935 g

2. Mass of the other components = 200g (misc)

3. Mass of the motors= 50 g + 150 g = 200 g

4. Mass of the cards = 130 g.

5. Mass of Arduino = 40g

    Total mass= 574.5 g

    Force = μmg = 0.3824 * m * 9.81 = 2.15514 N

    Torque = Fr 

    = 2.15514 * 1.4111 cm = 0.03041128 Nm 

    = 0.31010876 kgcm

    T(max) = Torque * 1.5 = **0.46516314 kg cm**

Thus we select NEMA 17 1.6 kgcm Stepper motor.

**For DC motor:**

Mass of 1 card = 130/54 = 2.407 g

Mass of DC motor = 150 g

Force F = μmg = 0.285*52.407*10^-3*9.81

= 0.1465 N

Torque = Fr = 0.1465 * (25*10^-2)m (distance which card needs to travel)

= 0.03663 Nm

= 0.37352 kg cm

Tmax = 1.5 * T = **0.56028 kg cm**

Therefore we use a 60 rpm 12V Grade A DC motor.

# Adaptor Sizing

**We are using 1 stepper motor and 1 DC motor for our project.**

For one DC geared motor load current = 300mA.

    Factor of Safety = 1.2

    300*1.2 = 360 mA

Therefore we use 12 V, 0.5A adapter for DC motor.

**For Stepper motor:**

We are using NEMA 17 1.6 kg-cm Stepper motor:

    Load current at max load = 1.4 A

    Factor of Safety = 1.2

    1.4*1.2 = 1.68 A

Therefore we use 5V, 2A adapter for NEMA 17 Stepper motor.

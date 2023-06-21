# Motor Sizing

 Total Mass = m(motor)+m(cards)+m(gear)+m(other Components)

    Force = μmg.

    Torque = Force * Radius

    T(max) = Torque * 1.5 (Factor of safety) .(N.m)

    T(max)= T(max)*100/9.8 . (Kg.cm)

    Speed of the Motor =

To calculate mass we need volume of the each components

    Volume of gear = 3623.832 mm^3.

**Calculation of mass =**

1. Mass of the gear = density * volume = 4.4935 g

2. Mass of the other components = 200g (misc)

3. Mass of the motors= 50 g + 150 g = 200 g

4. Mass of the cards = 130 g.

5. Mass of Arduino = 40g

    Total mass= 574.5 g

    Force = μmg = 0.5 * m * 9.81 =

    Torque = Fr =

    T(max) = Torque * 1.5 =

# Adaptor Sizing

**We are using 1 stepper motor and 1 DC motor for our project.**

For one DC geared motor load current = 300mA.

    Factor of Safety = 1.2

    300*1.2 = 360 mA

Therefore we use 12 V, 0.5A adapter for DC motor.

**For Stepper motor:**

We are using NEMA 17 4.8 kg-cm Stepper motor:

    Load current at max load = 2 A

    Factor of Safety = 1.2

    2*1.2 = 2.4A

Therefore we use 5V, 2.5A adapter for NEMA 17 Stepper motor.

***
**Welcome to the 0-12V-DC-supply wiki!**
***

This is how to make regulated dc power supply without using any microcontroller and here pwm generation is done simply by
OP-Amp circuit and mosfets.

here are the components i used for  the circuit.

***

### Component list :-

**1.Transformer 230/12v  (5A) :** This transformer is just used to step down 230v ac supply to 12v ac supply which is supplied for rectification.

![](https://parmarbhavik.files.wordpress.com/2015/12/img_20151022_1509361.jpg?w=300&h=225)

**2. Rectifier – AC MIC KBPC 3510 :** it will convert 12v ac supply (two wires incoming from transformer) to 12v DC (two wires going to regulator circuit  )

![](https://parmarbhavik.files.wordpress.com/2015/12/img_20151022_1510521.jpg?w=300&h=225)

**3. Regulator circuit  –**

This is very important part of circuit which is used to control voltage from 0-12v. main aim of variation of voltage by pwm circuit is to  avoid heat loss in resistor plus this circuit is useful in rpm variation in motors without changing the max torque.

![](https://parmarbhavik.files.wordpress.com/2015/12/img_20151022_1915021.jpg?w=768)

***

**Parts List**

U1	LM324N quad op-amp, 14-pin DIL socket

Q1	IRFZ44N n-channel mosfet

R1, R2, R6	100k (all resistors 0.25W 5% or better)

R3	56k

R4, R5	47k

R7	68k

R8	(see below)

C1	33n mylar film or ceramic disc

C2	220u 16V radial electrolytic

C3	100n ceramic disc

C4	4u7 16V radial electrolytic(kick-start option)

***

### Working:-

A 230V to 12V Step down transformer is used to convert 230V ac supply to 12v ac supply. Then Recitfier (AC MIC KBPC 3510) is used to convert AC supply to DC supply.

But the practical problem was that we were not getting exact 12v dc supply..instead the output was 14v.  So we designed a Voltage regulator circuit using LM324 OP-AMP IC and  IRFZ44N Mosfet using pulse width modulation.

The Deatiled description of LM324 IC and the use of pulse width modulation is given below:-

**LM324:-**

![](https://parmarbhavik.files.wordpress.com/2015/12/untitled1.png?w=768)

LM324 is a 14pin IC consisting of four independent operational amplifiers (op-amps) compensated in a single package. Op-amps are high gain electronic voltage amplifier with differential input and, usually, a single-ended output. The output voltage is many times higher than the voltage difference between input terminals of an op-amp.

These op-amps are operated by a single power supply LM324 and need for a dual supply is eliminated. They can be used as amplifiers, comparators, oscillators, rectifiers etc. The conventional op-amp applications can be more easily implemented with LM324.

***

**PWM Control**

![](https://parmarbhavik.files.wordpress.com/2015/12/untitled2.png?w=346&h=302)

Pulse-width modulation control works by switching the power supplied to the motor on and off very rapidly. The DC voltage is converted to a square-wave signal, alternating between fully on (nearly 12V) and zero, giving the motor a series of power “kicks”.

If the switching frequency is high enough, the motor runs at a steady speed due to its fly-wheel momentum.

By adjusting the duty cycle of the signal (modulating the width of the pulse, hence the ‘PWM’) ie, the time fraction it is “on”, the average power can be varied, and hence the motor speed.

***

**Advantages are,**

The output transistor is either on or off, not partly on as with normal regulation, so less power is wasted as heat and smaller heat-sinks can be used.
With a suitable circuit there is little voltage loss across the output transistor, so the top end of the control range gets nearer to the supply voltage than linear regulator circuits.
The full-power pulsing action will run motors at a much lower speed than an equivalent steady voltage.

**Disadvantages:**

Without adding extra circuitry, any motor speed signal is lost, as the motor electronics’ power supply is no longer continuous.
The 12V “kicks” may be audible if the motor is not well-mounted, especially at low revs. A clicking or growling vibration at PWM frequency can be amplified by case panels. A way of overcoming this by “blunting” the square-wave pulse is described in Application Note #58 from Telcom. (a 58k pdf file, right-click to download). I’ve tried this, it works, but some of advantage #3 is lost.
Some authorities claim the pulsed power puts more stress on the motor bearings and windings, shortening its life.
 
***

**How It Works**

![](https://parmarbhavik.files.wordpress.com/2015/12/untitled3.png?w=298&h=222)

An oscillator is used to generate a triangle or sawtooth waveform (green line). At low frequencies the motor speed tends to be jerky, at high frequencies the motor’s inductance becomes significant and power is lost. Frequencies of 30-200Hz are commonly used.

A potentiometer is used to set a steady reference voltage (blue line).

A comparator compares the sawtooth voltage with the reference voltage. When the sawtooth voltage rises above the reference voltage, a power transistor is switched on. As it falls below the reference, it is switched off. This gives a square wave output to the motor motor.

If the potentiometer is adjusted to give a high reference voltage (raising the blue line), the sawtooth never reaches it, so output is zero. With a low reference, the comparator is always on, giving full power.

***

**A Practical PWM Circuit:-**

![](https://parmarbhavik.files.wordpress.com/2015/12/untitled4.png?w=768)

This uses the LM324, a 14-pin DIL IC containing four individual op-amps and running off a single-rail power supply. The sawtooth is generated with two of them (U1A and U1B), configured as a Schmitt Trigger and Miller Integrator, and a third (U1C) is used as a comparator to compare the sawtooth with the reference voltage and switch the power transistor.

Rather than have the fourth op-amp sat there doing nothing, it’s used as a voltage follower to buffer the reference potential divider. The high input and low output impedance of this draws very little current from the PD, so high value thermistors can be used in the thermal version of this controller.

Here’s the very neat saw-tooth wave coming from the output pin on U1B. Frequency is about 130Hz with the components as shown, with the amplitude swinging between 3.5V and 9.5V on a 12V supply.

The reference voltage system is designed to apply a level ranging from 3V to 7.5V to the comparator. At 3V the motor is getting power all the time, at 7.5V about 30% of the time (when the sawtooth wave goes over 7.5V). Below is the pulse power applied to the motor at the minimum setting, which was just enough to keep my test motor spinning.

***
**Application:-**

This is applicable for the power requirements of 12V and 10A.

Mechanical appliances like motors , servos etc. And thus saving batteries which were earlier used to run motors.

this circuit can provide varying duty cycle to control rpm of motors.

Charging of lead acid batteries.
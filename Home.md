# **multiMotor library wiki:**

**multiMotor is an Arduino zip library built to facilitate the management of dc motors interfacing with a l293n motor driver**


***

## The Constructor

### multiMotor:

`multiMotor (_float_ voltage)`

_initializes a new multiMotor class_

**voltage** - sets the nominal voltage for the motor. This should be its operational voltage. The actual measured voltage may deviate from this nominal depending on load

does not return any value. This function's purpose is to build a multiMotor class for all other functions to use


***
## Functions for single channel motors:

The supported setup for single channel motors is shown below:

<img width="386" height="328" alt="Screenshot 2025-11-06 041157" src="https://github.com/user-attachments/assets/6df3e004-6150-4f38-99df-105b4628426f" />

a single motor controller cannot have more than 2 single channel motors

### initSingle

`initSingle (_int_ ctr1, _int_ ctr2, _int_ id, _int_ pwm)`

_initializes pin configuration for a single-channel motor_

**ctr1, ctr2** - the arduino digital pins connected to in1/in3 or in2/in4 on the motor driver depending on which channel is configured

**id** - the channel that the motor is being initialized onto

**pwm** - the arduino pwm digital pin connected to enA/enB on the motor driver depending on which channel the motor is set to

returns an integer, `1` or `2`,  representing the channel number of the initialized motor if initialization is successful

return `0` otherwise

### driveSingle

`driveSingle (_int_ id, _float_ power)`

_applies power to a single channel motor_

**id** - the channel of an initialized motor 

**power** - the amount of power applied to the motor, accepts scalar values between -100 and 100 

returns an integer, `1` or `2`,  representing the channel number of the motor if it has been successfully powered

returns `0` otherwise

***
## Functions for dual channel motors:

A dual channel motor involves connecting both output channels of the l293n driver to a single motor.

This configuration allows for overclocking of motors past the single-channel supply limit of 600-1200mA

The supported configuration for dual channel motors is as follows: 

<img width="520" height="545" alt="Screenshot 2025-11-06 042943" src="https://github.com/user-attachments/assets/5165b6e7-9159-4dea-a34f-10372dbe85b1" />

It is **highly recommended** to remove the 5v power supply jumper on the l293n and instead provide a 5v isolated power source through the 5v pin to avoid overloading the motor driver

It is **REQUIRED** that the VCC and GND lines for both channels are inline with each other. A short circuit will occur otherwise

You should also cool the motor controller. This configuration is not technically supported by the hardware but this library makes it possible. However, this will cause a lot of back-feeding into the driver as the motor driver itself is exploited to capacitate the voltage differences between both channels for synchronization. If the motor controller does overheat in this state, it can cause the motor to cease operations.

a single motor driver cannot have more than 1 dual channel motor

### initDual

`initDual (_int_ ctr1, _int_ ctr2, _int_ ctr3, _int_ ctr4, _int_ pwmA, _int_ pwmB, _float_ ocMaxWattage)`

_initializes a dual-channel motor_

**ctr1, ctr2, ctr3, ctr4** - the arduino digital pins connected to in1, in2, in3, in4 on the driver board, respectively

**pwmA, pwmB** - the arduino pwm digital pins connected to enA and enB on the driver board, respectively

**ocMaxWattage** - the maximum wattage limit allowable to overclock to

returns `1` if a dual channel motor has been initialized successfully

### driveDual

`driveDual (_float_ power, _float_ ocWattage)`

_applies power to a dual channel motor_

**power** - the amount of power applied to the motor, accepts scalar values between -100 and 100

**ocWattage** - the target overclock wattage

returns `1` if the motor has been powered successfully

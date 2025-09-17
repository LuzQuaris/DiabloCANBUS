# Motor Control through CAN BUS for Diablo Robot

Here's a basic CAN BUS motor communication for Diablo robot Documentation

## The CAN BUSES

Diablo Robot has 2 CAN BUS channel,

* `CAN BUS 1` - Control 3 Motors on the right
* `CAN BUS 2` - Control 3 motors on the left

## How to directly connect CAN

### connect your PC to a CAN,

Check if your CAN connected or not,

    ip addr

if it shows `can0` or `can(number)`, then your CAN is connected

### set the CAN link

after that, you can set CAN link to the motors with a bitrate of 1000000,

you can use :

    sudo ip link set can0 type can bitrate 1000000

### set up the CAN connection

    sudo ip link set up can0

if you want to read the data from the CAN, you can use 

    sudo candump can(number of your can)

## How to send data through CAN

you can send data directly through can using :
    
    cansend can(can number) (can ID)#(data in HEX number)

example :

    cansend can0 104#0000000000000000

## 3 IDS CAN DATA Diablo Robot

When you read the CAN DATA from the motors, there's 3 ID that will showed up,

* `CAN ID 097` - head tilting motor
* `CAN ID 098` - leg crouching motor
* `CAN ID 099` - wheel hub motor

each CAN ID represent the status of each motors

![Alt text](assets/diablo_robot.png)

## How to read the data

When you read the data, there's 8 pairs of letters besides the CAN ID, it represents an 8-bit HEX number :

![Alt text](assets/CAN DATA.png)

* `1st & 2nd bit number` - represents the speed data of the motor
* `3rd & 4th bit number` - represents the current feedback of the motor
* `5th & 6th bit number` - represents the position (encoder data) of the motor
* `7th bit number` - represents the error code
* `8th bit number` - represents the mode of the motor (will be explained later)

for example, we will take the first line of the picture above

![Alt text](assets/CAN_DATA 1.png)

this data means :

* `can0` - the can are connected to the can0 channel
* `097` - the CAN ID, this represents the status of the head tilting motor
* `[8]` - shows the number of bit data it receives
* `00 01` - 1st & 2nd bit number, this means the motor speed are 1
* `FF F6` - 3rd & 4th bit number, this means the current from the motor are -10A
* `12 C6` - 5th & 6th bit number, this means the encoder data are 4806
* `00` - 7th bit number, this means there's no error
* `00` - 8th bit number, this means the motors are on open loop mode

## Calibration

it's recommended to run the calibration before anything, you can send a CAN data with ID of 104 to run the calibration :

    cansend can0 104#0000000000000000

## Motor Mode

there's 4 mode to control the motor :

1. open loop (control the motor directly without any feedback, send pwm) - command code `00`
2. current loop (control the motor torque with by regulating motor current) - command code `01`
3. velocity loop (control the velocity of the motor using encoder feedback) - command code `02`
4. position ring (control the position/angle of the motor using encoder feedback) - command code `03`

## Set mode of the motor

you can send a CAN data with an ID of 105 to set the mode of the motor, then add 8-bit hex number that represents :

* `1st bit` - to change the head tilting motor mode
* `2nd bit` - to change the leg crouching motor mode
* `3rd bit` - to change the wheel hub motor mode
* `4th - 8th bit` - dummy data (all 0)

example :

    cansend can0 105#0000030000000000

this line means that we change the wheel hub motor (3rd bit number) to a position ring mode (command code `03`)

## Motor Drive

lastly, you can send a CAN data with an ID of 032 to send a value to the mode that you choose directly to the motor.

same as before, you need to send a 8-bit hex data.

* `1st & 2nd bit number` - controlling the head tilting motor
* `3rd & 4th bit number` - controlling theleg crouching motor
* `5th & 6th bit number` - controlling the wheel hub motor
* `7th & 8th bit number` - dummy data

you can send a value to control the motor following the mode that you assign to the motor. for example, if you send 100 to the motor that are in the position ring mdoe, the motor will move until the encoder value change to 100.

example :

!!! warning "change the wheel hub mode!"

    change the wheelhub motor mode to position ring first before running this to avoid any accidents

then you can run

    cansend can0 032#0000000000640000

because you change the wheel hub motor to a position ring mode, and send 100 (0004 means 100 in decimal), this will move the wheel hub motor until the encoder value 100

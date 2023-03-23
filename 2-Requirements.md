This page describes what components you will need to automate your LEGO train layout.

# PC requirements

- To run the software you will need a PC/Laptop running Windows or Linux. As of now, it has only been tested on Windows 10 and Ubuntu.
- To automate your LEGO devices the PC needs to have Bluetooth Low Energy (BLE) capabilities. Most mobile devices come with BLE capabilities. On a desktop PC you can use a modern Bluetooth USB dongle to enable the capability.

# Supported LEGO devices

## Pybricks firmware
Brickrail uses only official LEGO hubs and motors for layout operation and communication. This is great because most users that want to automate their LEGO Trains might already have a lot of these devices. The only caveat is that for operation with brickrail, the LEGO hubs need the pybricks firmware. Pybricks is a open source project that enables your LEGO hubs to run complicated and efficient micropython programs. This enables the layout operation in brickrail as well. pybricks is very easy to install and it is even easier to go back to the official firmware. The way to install this firmware is described in a later section. Visit the pybricks website to see the other possibilities enabled by the firmware.

## Trains
To automate LEGO trains, you have to have at least one Train running a LEGO PoweredUp City Hub and a PoweredUp compatible LEGO Motor. The train also needs a Lego Color & Distance Sensor pointed down at the track. Most current LEGO City Train sets come with the hub and a motor, but the sensor needs to be sourced separately. You can get one at the LEGO Shop or at bricklink.

In summary, per train you need:
- 1 Lego bluetooth hub compatible with pybricks (Lego City PoweredUp hub recommended)
- 1 PoweredUp Motor capable of running the train (Lego PoweredUp Train Motor recommended)
- 1 Boost Color & Distance Sensor

## Layout

### Block markers

The Layout will be automated using "blocks" which are sections of the track marked using colors on the track at each end. The train will only be able to stop in these blocks. To detect them reliably, the colors need to have a high chroma value. This means bright and very saturated colors work best. I recommend regular Blue or Red LEGO 2x8 plates mounted centered on a straight LEGO Track. You will need at least two of them per block.

### Switch motors

If you want to run a more complicated layout than a simple loop, you'll need to incorporate switches. For automation, at least some of these switches need to be motorized. Any pybricks-compatible LEGO motor will do.

You'll also need a mechanism that switches your switch using a ~0.3 second long pulse of the motor in one direction, and switches the other way with a pulse in the other direction. The pulse can be configured in the layout_controller micropython file.

It is also theoretically possible to modify the behavior so the switch is operated with certain motor angle if a motor with angle sensor is used, but that is not officially implemented yet.

### Layout controllers
To operate all switch motors as well as other future stationary devices like rail crossings and signals, brickrail uses a stationary "Layout controller" hub that can be any pybricks-compatible LEGO Bluetooth hub. Lego Technic "Control+" hubs are recommended because they are price-efficient and have 4 ports. You can get them quite cheaply on Bricklink.

How many layout hubs you will need depends on how many switches/stationary devices need to be automated and the distance between them. If the switches are far apart you will need either a 3rd party extension cable or you need to operate two layout controller hubs for the two switches.
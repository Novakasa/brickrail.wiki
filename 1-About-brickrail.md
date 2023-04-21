## What's brickrail?

The brickrail project enables you to automate your LEGO Train layout. It aims to be as easy to setup as possible while allowing a lot of complexity in your train layout. Except for a BLE-capable PC you don't need any non-LEGO hardware to automate your trains!

The brickrail project spans a GUI Software running on your PC as well as micropython programs running on your trains and stationary LEGO hubs. This is possible due to the [pybricks](https://pybricks.com/) firmware running on the LEGO hubs, unlocking a lot of processing and communication capabilities of these devices.

The brickrail GUI is developed in the Godot game engine. The automation principles and track geometry are inspired by the model train automation software Rocrail.

The GUI enables you to create and run your layout virtually, so you can test your train operations before even needing a single LEGO train.
Once you want to control your layout, you can install the pybricks firmware on your hubs and add them to your brickrail project. The GUI runs  a Python server in parallel, which connects to the Hubs via Bluetooth Low Energy. The Server talks to the GUI using websockets.

## Other LEGO Train automation projects
### [MattzoBricks](https://mattzobricks.com/)
MattzoBricks is a large knowledgebase and collection of software for microcrontrollers to enable automation on a large scale using the model train automation software Rocrail. It is very comprehensive with a large amount of documentation and videos, but you need to source a lot of 3rd party hardware and be willing to tinker with electronics as well as programming/configuring microcontrollers to start automating your layout. Since these tools use WIFI as the main means of communication, it scales better than a BLE-operated layout.
### [Brick Automation Project](https://github.com/Cosmik42/BAP)
On the other side of the spectrum, this project aims to enable some amount of automation using only official LEGO Hardware as well as official LEGO firmware. It does not feature a virtual layout and limits you to simple pre-programmed behavior of your trains and switches. It is not actively maintained anymore.

See also the Brick Automation Project [page on lgauge](https://lgauge.com/article.php?article=trains/gallery/articles/bap).

## How to install Brickrail

- Head to the releases page on the brickrail Github repository: https://github.com/Novakasa/brickrail/releases
- Download the .zip archive matching your platform (not the source code)
- Unzip the archive to your favorite directory
- Execute the Brickrail binary (Brickrail.exe on Windows, Brickrail.x86_64 on Linux)
- That's it!

On Linux, you might need to enable execution permission for the executable to be able to run it.



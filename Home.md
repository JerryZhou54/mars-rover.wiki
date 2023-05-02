# Gesture-Controlled Rover

**Team Members: Yongnuo Yang, Chenhao Hu, Wei Zhou**

**Georgia Institute of Technology**


## Table of Content
* [Project Idea](#project-idea)
* [Parts List](#parts-list)
* [Schematic and Connection Guide](#schematic-and-connection-guide)
* [Demo](#demo)
* [Source Code](#source-code)
* [Future Direction](#future-direction)
## Project Idea

The idea of our project is inspired by the NASA Mars Exploration Rovers that can be controlled remotely from the Earth, where their movements are carefully planned and executed by scientists and engineers. However, with mbed, we are now creating a small “rover” that can be controlled by moving your smartphone around via Bluetooth connection. A camera and a streaming server are also set up to allow the users to explore their surroundings in a fun and interactive way, just like the Mars scientists explore the Red Planet.

![image](https://user-images.githubusercontent.com/13652704/235539486-0599f50c-3c7f-4efa-aa45-f83bf08c12aa.png)

## Parts List

| Part Name                     | Counts | Comments                            |
| ----------------------------- | ------ | ----------------------------------- |
| mbed LPC 1768                 | 1      |                                     |
| Raspberry Pi Zero W           | 1      |                                     |
| Pi camera v2.1                | 1      |                                     |
| Adafruit Bluefruit BLE module | 2      | One for controlling and one for RPC |
| Dual H-bridge                 | 1      | tb6612fng                           |
| Gearbox motor                 | 2      | Dagu HiTech Ele - 140 RPM           |  
  
  

| Power        |                                    |
| ------------ | ----------------------------------------------- |
| Power Consumption| ~4.4W (max.)                                     |
| Power Supply | 4* 1.5V AA batteries for motors and peripherals |
|              | 5V Power bank for mbed and Pi                   |

## Schematic and Connection Guide
## Demo

[Bluetooth RPC Demo Video](https://www.youtube.com/watch?v=wnsmShq-s0k)

[Controlling and Camera Streaming Demo Video](https://www.youtube.com/watch?v=jJM8mu9DrNA)


## Source Code
## Future Direction 
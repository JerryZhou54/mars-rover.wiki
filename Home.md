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
| LCD uLCD-144-G2               | 1      |                                     |
  
  

| Power        |                                    |
| ------------ | ----------------------------------------------- |
| Power Consumption| ~4.4W (max.)                                     |
| Power Supply | 4* 1.5V AA batteries for motors and peripherals |
|              | 5V Power bank for mbed and Pi                   |

## Schematic and Connection Guide

### Remote Control Module

|  Adafruit Bluetooth LE (Phone Data)   | Module | Mbed | Voltage Source |
| ------------------------------------- | ------ | ---- | -------------- |
|                                       | TX     | p14  |                |
|                                       | TX     | p13  |                |
|                                       | CTS    | GND  | GND            |
|                                       | VIN    | VBAT | VBAT           |
|                                       | GND    | GND  | GND            |
| **Adafruit Bluetooth LE (RPC Control)** | **Module** | **Mbed** | **Voltage Source** |
|                                       | TX     | p27  |                |
|                                       | RX     | p28  |                |
|                                       | CTS    | GND  | GND            |
|                                       | VIN    | VBAT | VBAT           |
|                                       | GND    | GND  | GND            |
| **LCD uLCD-144-G2**                   | **Module** | **Mbed** | **Voltage Source** |
|                                       | TX     | p10  |                |
|                                       | RX     | p0   |                |
|                                       | RST    | p11  |                |
|                                       | 5V     |      | VBAT           |
|                                       | GND    | GND  | GND            |

### Motor Movement Module

|  Dual H-Bridge TB6612FNG (Left Pins)  | Module | Mbed | Voltage Source | Motor |
| ------------------------------------- | ------ | ---- | -------------- | :---: |
|                                       | A01    |      |                | LM Pos |
|                                       | A02    |      |                | LM Neg |
|                                       | B01    |      |                | RM Pos |
|                                       | B02    |      |                | RM Neg |
|                                       | VM     |      | VBAT           |       |
|                                       | VCC    |      | VBAT           |       |
|                                       | GND    | GND  | GND            |       |
| **Dual H-Bridge TB6612FNG (Right Pins)**  | **Module** | **Mbed** | **Voltage Source** | **Motor** |
|                                       | PWMA     | p21  |                |       |
|                                       | AIN1     | p22  |                |       |
|                                       | AIN2     | p23  |                |       |
|                                       | PWMB     | p24  |                |       |
|                                       | AIN1     | p25  |                |       |
|                                       | AIN2     | p26  |                |       |
|                                       | STBY     |      | VBAT           |       |

### Pi-Camera Module
|  Adafruit Bluetooth LE (Phone Data)   | Module | Mbed | Voltage Source |
| ------------------------------------- | ------ | ---- | -------------- |

### Block Diagram
![Schemati](https://user-images.githubusercontent.com/43317551/235796059-c6a657f3-ea1a-4805-8ebf-00d81dcc2429.png)

### Pi Camera Web streaming setup guide
1. Connect raspberrypi with picamera
2. Connect raspberrypi and your device under the same wifi network
3. Remote ssh into raspberrypi from your device, and run the python script (which can be found in the source code section)
4. Now you can see the live stream by visiting http://raspberrypi:8000 from any device you want!


## Demo

[Bluetooth RPC Demo Video](https://www.youtube.com/watch?v=wnsmShq-s0k)

[Controlling and Camera Streaming Demo Video](https://www.youtube.com/watch?v=jJM8mu9DrNA)


## Source Code
mbed part
```C
#include "Motor.h"
#include "SerialRPCInterface.h"
#include "Thread.h"
#include "mbed.h"
#include "rtos.h"
#include "uLCD_4DGL.h"

uLCD_4DGL uLCD(p9, p10, p11);
Motor L(p24, p29, p30);
Motor R(p21, p22, p23);
SerialRPCInterface
    rpcBT(p28,
          p27); // a seperate BLE module for the remote procedure call interface
Serial dev(p13, p14); // the "controller" BLE module receiving data form the
                      // smartphone to control the car
Mutex m;
volatile bool valid_input = false;
volatile bool is_tilt = true, is_backup = false;
volatile float lSpeed = 0.0, rSpeed = 0.0;
// RPC Variables Section
// This ensures the variables below can be modified remotely
int collision_on = true;
float speedLimit = 0.95, sensitivityStep = 0.1;
int detection_range = 170;
RPCVariable<int> RPCcollision(&collision_on, "COLLISION_ON");
RPCVariable<float> RPCspeedLimit(&speedLimit, "SPDLIM");
RPCVariable<float> RPCspeedsensitivityStep(&sensitivityStep, "SENS");
RPCVariable<int> RPCdetectionRange(&detection_range, "DT_THRESHOLD");
/*
    motor: RTOS function for controlling motor speed
*/
void motor() {
  while (1) {
    // set the speed to the desired value every 10 ms
      L.speed(lSpeed);
      R.speed(rSpeed);

    Thread::wait(10);
  }
}

union f_or_char { // for storing data from smartphone IMU
  float f;
  char c[4];
};
/*
    tilt: processing IMU data, calculate tilt, and set new desired speed vals
*/
void tilt() {
  char bchecksum = 0;
  char temp = 0;
  union f_or_char x, y, z;
  while (1) {
    m.lock();
    bchecksum = 0;
    if (dev.readable()) {
      temp = dev.getc();
      if (temp == '!') {
        valid_input = false;
        if (dev.getc() == 'A') { // Accelerometer data packet
          for (int i = 0; i < 4; i++) {
            temp = dev.getc();
            x.c[i] = temp;
            bchecksum = bchecksum + temp;
          }
          for (int i = 0; i < 4; i++) {
            temp = dev.getc();
            y.c[i] = temp;
            bchecksum = bchecksum + temp;
          }
          for (int i = 0; i < 4; i++) {
            temp = dev.getc();
            z.c[i] = temp;
            bchecksum = bchecksum + temp;
          }
          if (dev.getc() == char(~('!' + 'A' + bchecksum))) { // checksum OK?
            if (x.f <= -0.4) {
              // turn right, so reduce right motor speed
              rSpeed -= 0.1;
              if (rSpeed < 0) // avoid oversteering
                rSpeed = 0;
              valid_input = true;
            } else if (x.f >= 0.4) {
              // turn left
              lSpeed -= 0.1;
              if (lSpeed < 0) // avoid oversteering
                lSpeed = 0;
              valid_input = true;
            }
            if (y.f >= 0.3) {
              // go foreward, the accelaration is based on the sensitivity set
              rSpeed += sensitivityStep;
              lSpeed += sensitivityStep;
              valid_input = true;
              back_up = false;
            } else if (y.f <= -0.3) {
              // go backward, the accelaration is based on the sensitivity set
              rSpeed -= sensitivityStep;
              lSpeed -= sensitivityStep;
              back_up = true;
              valid_input = true;
            }
            if (!valid_input) {
              // if no valid input is received, the car should stop eventually
              if (lSpeed > 0.1) {
                lSpeed -= sensitivityStep;
              } else if (lSpeed < -0.1) {
                lSpeed += sensitivityStep;
              } else {
                lSpeed = 0;
              }
              if (rSpeed > 0.1) {
                rSpeed -= sensitivityStep;
              } else if (rSpeed < -0.1) {
                rSpeed += sensitivityStep;
              } else {
                rSpeed = 0;
              }
            }
            // check for left and right speed under the speed limit
            if (lSpeed > speedLimit)
              lSpeed = speedLimit;
            if (rSpeed > speedLimit)
              rSpeed = speedLimit;
            if (lSpeed < -speedLimit)
              lSpeed = -speedLimit;
            if (rSpeed < -speedLimit)
              rSpeed = -speedLimit;
          }
        }
      } else {
        lSpeed = 0;
        rSpeed = 0;
      }
    }
    m.unlock();
    Thread::wait(50);
  }
}

int main() {
  Thread thread1(tilt);   // RTOS thread for controlling
  Thread thread2(motor);  // RTOS thread for motor
  uLCD.baudrate(3000000); // maximize the baud of uLCD so it refreshes faster
  // RTOS thread for uLCD display
  while (1) {
    m.lock();
    uLCD.color(WHITE);
    uLCD.text_height(2);
    uLCD.text_width(2);
    uLCD.printf("\n\nPWR_LIM:\n");
    uLCD.color(GREEN);
    uLCD.printf("%.1f%%\n\n", speedLimit * 100);
    uLCD.color(WHITE);
    uLCD.printf("SENS:");
    uLCD.color(GREEN);
    uLCD.printf("%.0f\n\n", sensitivityStep * 10);
    uLCD.color(WHITE);

    m.unlock();
    Thread::wait(2000); // refresh every 2 secs
    m.lock();
    uLCD.cls();
    m.unlock();
  }
}
```
pi camera part
```C
import io
import picamera
import logging
import socketserver
from threading import Condition
from http import server

PAGE="""\
<html>
<head>
<title>picamera MJPEG streaming demo</title>
</head>
<body>
<h1>PiCamera MJPEG Streaming Demo</h1>
<img src="stream.mjpg" width="640" height="480" />
</body>
</html>
"""

class StreamingOutput(object):
    def __init__(self):
        self.frame = None
        self.buffer = io.BytesIO()
        self.condition = Condition()

    def write(self, buf):
        if buf.startswith(b'\xff\xd8'):
            # New frame, copy the existing buffer's content and notify all
            # clients it's available
            self.buffer.truncate()
            with self.condition:
                self.frame = self.buffer.getvalue()
                self.condition.notify_all()
            self.buffer.seek(0)
        return self.buffer.write(buf)

class StreamingHandler(server.BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == '/':
            self.send_response(301)
            self.send_header('Location', '/index.html')
            self.end_headers()
        elif self.path == '/index.html':
            content = PAGE.encode('utf-8')
            self.send_response(200)
            self.send_header('Content-Type', 'text/html')
            self.send_header('Content-Length', len(content))
            self.end_headers()
            self.wfile.write(content)
        elif self.path == '/stream.mjpg':
            self.send_response(200)
            self.send_header('Age', 0)
            self.send_header('Cache-Control', 'no-cache, private')
            self.send_header('Pragma', 'no-cache')
            self.send_header('Content-Type', 'multipart/x-mixed-replace; boundary=FRAME')
            self.end_headers()
            try:
                while True:
                    with output.condition:
                        output.condition.wait()
                        frame = output.frame
                    self.wfile.write(b'--FRAME\r\n')
                    self.send_header('Content-Type', 'image/jpeg')
                    self.send_header('Content-Length', len(frame))
                    self.end_headers()
                    self.wfile.write(frame)
                    self.wfile.write(b'\r\n')
            except Exception as e:
                logging.warning(
                    'Removed streaming client %s: %s',
                    self.client_address, str(e))
        else:
            self.send_error(404)
            self.end_headers()

class StreamingServer(socketserver.ThreadingMixIn, server.HTTPServer):
    allow_reuse_address = True
    daemon_threads = True

with picamera.PiCamera(resolution='640x480', framerate=24) as camera:
    output = StreamingOutput()
    camera.start_recording(output, format='mjpeg')
    try:
        address = ('', 8000)
        server = StreamingServer(address, StreamingHandler)
        server.serve_forever()
    finally:
        camera.stop_recording()
```

## Summary and Future Direction 

**By the project, the following achievements are accomplished**
- Rover is responsive to tilting  
  - Steer left / right, forward / backward based on the smartphone’s tilting  
  - Minimized oversteering  
  - Accelerates and decelerates based on tilting and sensitivity parameter  
- Mode adjustment & Device Status display
  - Make our rover highly configurable and user friendly
- PiCamera Live Streaming
  - High frame rate and video quality  

**Further Improvement includes**  
- Collision detection 
  - Using sonar to obtain distance and setting interrupt to stop the rover 
- Solar Panel 
  - Given the power consumption, the solar panel may not be feasible due to the surface area required and its weight 


## Fully Assembled Final Product!
<img width="252" height="336" alt="IMG_2899" src="https://github.com/user-attachments/assets/60f0e46b-b5ac-45ed-b98c-b942abaabac3" />
<img width="252" height="336" alt="IMG_2901" src="https://github.com/user-attachments/assets/f1c2f602-11bc-4498-b793-7f1733120801" />

## WATCH MY ROBOTIC HAND IN ACTION:
**https://github.com/user-attachments/assets/4aae49fc-00d9-4c19-a4a2-ec916af79c52**

 
 ### [Live Demo: Click Here to Open the Hand Tracker](https://echo-sel.github.io/Hand-Tracker/)
> *Please ensure your webcam is enabled to track hand movements.*
Web-Based Real-Time Hand & Finger Tracker

This project allows you to control a 5-finger robotic hand in real-time using a webcam and a standard web browser. It hosts a local web server on a MicroPython-compatible microcontroller (like a Raspberry Pi Pico W or ESP32), serves a webpage utilizing Google MediaPipe, tracks hand landmarks, and translates those movements directly into physical servo motions via a PCA9685 I2C servo driver.

⚠️ **Note: Currently optimized and tested exclusively for Google Chrome due to WebGL/Webcam permissions and specific MediaPipe WebAssembly execution requirements.**

Features:

  - **Lightweight-Broswer based hand tracking** 
  - **5 finger servo control**
  - **Smooth finger motion VIA LERP smoothing function**
  - **Low latency Updates**

## Configuration & Setup
### Create your secret.py
   
   - Before flashing your microcontroller, you must create a file named secret.py in the root directory of your device. Copy and paste the template below and update it with your network credentials:
    
## secret.py
```python
SSID = "wifi_name"
PASSWORD = "wifi_password"
```
## Static IP settings (Adjust to match your router's subnet)
```python
STATIC_IP = ""
SUBNET_MASK = ""
GATEWAY = ""
DNS = ""
```
## Servo Channel Map
If your servos are plugged into different pins on the PCA9685 board, modify the dictionary at the top of main.py:
```python
self.fingers = {
    'thumb':  {'servo_channel': 15, ...},
    'index':  {'servo_channel': 11, ...},
    'middle': {'servo_channel': 14, ...},
    'ring':   {'servo_channel': 13, ...},
    'pinky':  {'servo_channel': 12, ...},
}
```


Note: This project was initally started in august, 2025 however I did not have a personal github account until May, the initial version of the hand tracker can be found here https://github.com/adham-elshabrawy/Hand-Tracker$0

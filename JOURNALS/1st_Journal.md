Today my components for this project arrived which are -

Waveshare 1.69″ IPS LCD (ST7789V2, 240×280, 4-R5 rounded corners) — Main color display
KY-040 360° Rotary Encoder (+ Black Knob Cap) — Scroll wheel & center click
ESP32-S3-WROOM-1 N16R8 (16MB Flash, 8MB PSRAM, Dual USB-C) — Phase 1 microcontroller
15mm Piezo Buzzer — Acoustic click/tick feedback
ERM Coin Vibration Motor (1027) — Haptic feedback
5mm LDR Light Sensor — Auto screen brightness
TP4056 USB-C Charger Module — Li-Po battery charging & protection
1P3T Slide Switch — Power / Hold switch
170-Point Mini Breadboard & Jumper Wires — Prototyping setup

which I had order through the hardware grant

Today I have build an fill working UI (with demo data) on the wave share display and I used my esp32 s3 instade of the raspberry pi 0 two w as planned as i dont have that at this movement .
the rotary navagation is done 


I will start building on is as soon as its in my hand (after shiping is milestone and getting the hardware grant) 

In this milestone i will fully make it interactive with -
haptics (vibration)
pizo-burrer
and auto brightness (through ldr sensor )
4 navigation buttons with the rotary wheel
3 bazel buttons for more functionalities

Why I swiched from Raspberry Pi Zero 2 W to bare ESP32-S3-WROOM-1-N16R8:
Pi Zero 2 W / Zero W were out of stock in India and Radxa Zero 3W was ~₹6,000.
Bare ESP32-S3 gives <1s instant boot, 14–35+ hr battery on 2× 1300mAh parallel LiPos, native USB-C programming, and built-in ADC for the LDR and battery monitor.

I builded and uploaded the all pcb schematic and gerbers files including for JLCpcb 

Also created the 3d render for the case I know it is not the best but I tried my best as I am new to it .



I have written the journal so it jets easy to track the progress and next goal 

So far it fun to work with.
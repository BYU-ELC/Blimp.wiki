The PCB for the blimp is not very complicated. The main components are:

- ESP-WROOM32: The microcontroller with Bluetooth and Wifi capabilities. We did this bare board rather than using the ESP32 dev board to save a significant amount of weight. This led to many unforeseen problems for which we found solutions that can be found in the ESP32 Bare Board Requirements page. 

- L293DD: This is the surface-mount version of the L293D Motor Driver. [Datasheet](https://www.st.com/content/ccc/resource/technical/document/datasheet/04/ac/22/f9/20/5d/43/a1/CD00000059.pdf/files/CD00000059.pdf/jcr:content/translations/en.CD00000059.pdf)

- LD1117: This is the voltage Regulator. We got it from the EcEn Shop. Make sure to get the 3.3V version, not the 5V version. They have the same name. [Datasheet](https://www.st.com/resource/en/datasheet/ld1117.pdf)

- MPU6050: This is the gyroscope & accelerometer. We got it working, but didn't use the data for control. This is a task for next summer. If you look at it in the Blimp schematic, you will see there is a lot of capacitors and resistors on the pins. These are just copied from the [breakout board's schematic](https://42bots.com/tutorials/arduino-uno-and-the-invensense-mpu-6050-6dof-imu/). This is the [datasheet](https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf).

MPU6050 Breakout board Schematic: 
![MPU6050 Breakout Schematic](https://42bots.com/wp-content/uploads/2014/03/MPU6050-V1-SCH.jpg)

- Reset button and programming switch: There is a button on the PCB that just resets the ESP32, same as on the dev board. There is also a switch that allows you to switch between programming and operating mode. 

- USB to Serial external board: There is a separate board with a USB end on it and 6 male pins on the other that we used to upload code. When you need to upload a new program, make sure the jumper is on 3.3V

![usb to serial](https://i.ebayimg.com/images/g/4FwAAOSwpe5gSwGa/s-l1600.png)

Also, Make sure it is pointing this direction:

![usb-to-serial](https://lh3.googleusercontent.com/OZHH84QMlszDdPUlbzO8o8f3EyJHqtQ0uDzwkPoqXigbjD2ge71wVyCBrHW066QUA1RxLmBS_BsmsWL0i6maS_4JAG4t6BmYnl3U67vrpnA2v3E_ijNFG6uqf4CyJG__ezSpIkGdpYi1is7Mx-OQUtv-JNZKAUx1GuQuWiH_9GjMKyeFiDeZz8xrW9pVAotvSRF5-s8GQ0A9UXy28hxUmNTWwvdL6NKmGswZ-FxPWzI_l3vaNvy9oMSA49yeBrT6Qa-1WUWrZj9bao9huio4KowlmwOT1spP3e5YFr8JTLE3gdxmzpiTXuM13eZEiM5Eyrwend2L5EiZ9zqEdWk4V-nHrm_zJCHJW-Y-4FJsOqwat7dxeK8SrTG0QelhDUd0p5UWCP-JcjJo7fy75f83LgB-zzEVm9Cxgj9Ca9vHopD_9y2RrxI1wYs0IhZYM_PrRfSqnBesb67zf7_6xGte5LGQ8v9NKcj6sHLvMtI85XVjooPFHWVINjUB1IRU9gl4AFG2YL5GB1FiRpYxEPbMYbiYRy0hejphYPPHvPtxojoW17Z-bs00TDaBpOBaVwcz7Bx6D6qeRhFFRTIh3a10nhO9r8y2jJbJnxPy4-i0BhIhlq11zg9XfUlQakVYHDEsyvfLHK46pHqN6LGj81QMQ513GmFQxe_hQ1rDOOXBWTF-dvjzyWkiX6UdNqfxhZvFph8E-87Hu-sog48uP5ZAeJkS=w1116-h1486-no?authuser=0)
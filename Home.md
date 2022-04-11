Welcome!

7inch DSI LCD(C)
Currently this display have some closed source drivers/modules for video output, touch and backlight.

![Block_Schematics](https://user-images.githubusercontent.com/3992169/162824626-7d2504d7-594d-4bba-8c65-67fdb608b883.png)
* [GT911_Datasheet.pdf](https://github.com/xstsx/7inch-DSI-LCD-C/files/8467428/GT911_Datasheet.pdf)
* [ICN6211.pdf](https://github.com/xstsx/7inch-DSI-LCD-C/files/8467436/ICN6211.pdf)
* [stm32g031j6.pdf](https://github.com/xstsx/7inch-DSI-LCD-C/files/8467438/stm32g031j6.pdf)

Option 1:
![Block_Schematics_fix](https://user-images.githubusercontent.com/3992169/162826380-aa3a2c61-0827-4e7c-a757-05af6da3565f.png)
Get rid of the MCU (Initialization of ICN6211, Controlling backlight).
* LED Backlight -> Raspberry PI GPIO (PWM)
* ICN6211 -> [ICN6211 Device Tree](https://github.com/raspberrypi/linux/blob/rpi-5.15.y/Documentation/devicetree/bindings/display/bridge/chipone,icn6211.yaml) 
* GT911 -> [GT911 Device Tree](https://github.com/raspberrypi/linux/blob/rpi-5.15.y/Documentation/devicetree/bindings/input/touchscreen/goodix.yaml)

WIP
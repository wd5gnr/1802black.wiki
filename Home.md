Welcome to the 1802black wiki!
===

This code should run on any STM32F "blackpill" style board. It will nearly fill at 128K device, but I use a 256K device. In particular: [this one](https://www.amazon.com/dp/B07XBWGF9M). There is a Raspberry Pi Pico version in the pico branch. This is likely to become the main branch in the future.

You don't need any additional hardware, although I plan to have it support the KIM UNO hardware soon, optionally.

If you are using the board I linked to, the schematic is [here](https://w.electrodragon.com/w/images/d/d4/STM32_Mini_F401_STM32F401CCU6_SCH.jpg). If you close jumper 1 (switch it up), the device will autoboot the ROM at 8000H. Otherwise, you wind up in front panel mode. You can learn more about that mode on the [original project](https://github.com/wd5gnr/1802uno). If you are using a different board, that switch brings PB2 low.

To program that board, you need to use DFU mode and raise switch 3. I find I usually have to unplug and plug it in after switching it. A reset doesn't do it. However, the Arduino IDE can program it and then run the program without moving the switch or touching the reset button. This works most of the time. Platform I/O, it seems, can't do this and you have to throw the switch each time.

Speaking of Platform I/O, I was unable to make the serial port work reliably, so this project uses the Arduino IDE with the STM32 board package. However, there have been some odd problems (probably mitigated) with the USB serial support even with the Arduino IDE setup.

Video
===
[![IMAGE Video](http://img.youtube.com/vi/mtRIymMLkuw/0.jpg)](https://www.youtube.com/watch?v=mtRIymMLkuw)


The terminal program in the video is Minicom running with Cool-Retro-Terminal.



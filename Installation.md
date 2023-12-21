The original version of this file is from the Corsair Lighting Protocol GitHub project.
***



Arduino Uno and Arduino Mega are based on an **ATmega328** and **ATmega16U2**, yes two microcontrollers on one board. The ATmega328 does not handle the USB communication on the Arduino boards, the ATmega16U2 handles the communication. The sketch you upload is uploaded to the ATmega328, so you can't change what the ATmega16U2 is doing. But that is important for the Corsair Lighting Protocol library. The library needs control over the USB communication in such a way that:
 1. VID and PID can be changed
 2. A new USB Endpoint can be defined
 3. HID Reports can be sent and received

Nothing can be done with the normal Arduino Uno and Mega because you can not program the ATmega16U2.

To get Corsair Lighting Protocol working on an Arduino Uno or Mega [HoodLoader2](https://github.com/NicoHood/HoodLoader2) must be used.
HoodLoader2 is a bootloader to reprogram the ATmega16U2.

**If anything goes wrong while burning the HoodLoader2 bootloader you can 'brick' your Arduino. It's up to you to decide what to do with your Arduino.**

### Setup HoodLoader2 on Arduino
1. Burn the HoodLoader2 bootloader on your Arduino.
   You can find the instructions in the [HoodLoader2 Wiki](https://github.com/NicoHood/HoodLoader2/wiki/Hardware-Installation).
1. Verify that HoodLoader2 bootloader was correctly installed.
   See [Verify-installation](https://github.com/NicoHood/HoodLoader2/wiki/Verify-installation).
1. read [how to use reset with HoodLoader2](https://github.com/NicoHood/HoodLoader2/wiki/How-to-use-reset)
1. read [how to upload sketches using HoodLoader2](https://github.com/NicoHood/HoodLoader2/wiki/Uploading-programs)

### Install libraries and boards
1. Use the Arduino IDE Library Manager to install the libraries.
   Open the Library Manager in Arduino IDE via Tools->Manage Libraries...
1. Search for "Corsair Lighting Protocol" and install the Corsair Lighting Protocol library.
1. Search for "FastLED" in the Library Manager and install the FastLED library.
1. Install the [CLP Boards](https://github.com/Legion2/CorsairLightingProtocolBoards).
   They can be installed by following the [CLP Boards installation guide](https://github.com/Legion2/CorsairLightingProtocolBoards#how-to-use-these-boards-in-arduino).
1. Install the HoodLoader2 Boards.
   They can be installed by following the [Software Installation guide](https://github.com/NicoHood/HoodLoader2/wiki/Software-Installation).
1. Verify the boards are installed correctly.
   `HoodLoader2 Boards` and `Corsair Lighting Protocol Boards` must both be installed as shown in the screenshot.

   ![Verify Board Installation](https://github.com/SpaceYetiStudios/CLP_Non_Addressable/blob/e780ad9066482fd1bdc5fee0890baa64a675a242/images/verify-boards-installation.png)

### Upload the Sketches
1. exit iCUE and make sure it's not running in the background
1. open the .ino file in the IDE that you downloaded earlier
1. select Tools->Board->HoodLoader2 Uno/Mega 2560
1. select the COM port of your Arduino
1. Hit upload to upload the `HoodLoader2CLPUnoMegaController_NonAddressable` to the IO MCU
1. open File menu->Examples->Corsair Lighting Protocol->HoodLoader2CLPBridge
1. select Tools->Board->CLP HoodLoader2 16u2
1. select Tools->Device->Lighting Node PRO
1. select the COM port of your Arduino, this could have changed since you uploaded the other sketch
1. Hit upload to upload `HoodLoader2CLPBridge` to the 16u2
1. open iCUE or SignalRGB

### Troubleshooting
#### Upload problem?
Short the reset pin twice to enter bootloader mode manually as described [here](https://github.com/NicoHood/HoodLoader2/wiki/How-to-use-reset).
Then retry uploading with the new COM port.
After the upload, you may have to exit the bootloader mode by short the reset pin once.

#### Why does the COM port change?
If you upload to the 16u2 the USB IDs of the Arduino change and the board will get a new COM port.
The COM port will be the same for the same USB IDs.
The USB IDs include VID, PID, and Serial Number.

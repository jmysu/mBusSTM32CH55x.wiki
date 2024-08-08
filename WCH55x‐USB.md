 ## JimmyCraft's project WCH55x-USB@mBusSTM32USB wiki    <br>
 ❗ CH(551|552|554)∈CH55x;  CH55x!=CH559 ❗<br>

 運行**USB** 徑由四脈: 主脈**控制** 並可**中斷** 又有**批量** 偶為**同步** <br>
 (欲學神功 毋須自宮 熟習本法 脈控暢通) 😄 <br>
 <img src="https://github.com/jmysu/mBusSTM32USB/blob/main/pic/USBtransfer.jpg" width=40%>  <br>
 <br>

 說四為零 論一實二 虛虛實實 實實虛虛 &emsp; &emsp; (歡喜就好)❗   
 <img src="https://github.com/jmysu/mBusSTM32USB/blob/main/pic/CH554EP0.jpg" width=45%> <img src="https://github.com/jmysu/mBusSTM32USB/blob/main/pic/CH554EP123.jpg" width=45%> <br>
<br>

> [Control Transfer ](https://github.com/jmysu/mBusSTM32USB/tree/main/firmware/PlatformIO.MCS51/hidBlinky_Cntrl.MCS51) hidBlinky_Cntrl, Control transfer to start/stop LED blinking.<br>
  [INT Transfer ](https://github.com/jmysu/mBusSTM32USB/tree/main/firmware/PlatformIO.MCS51/hidBridge_INT.WCH51) hidBridge_INT, Interrupt transfer to control LED.<br>
  [Bulk Transfer ](https://github.com/jmysu/mBusSTM32USB/tree/main/firmware/PlatformIO.MCS51/hidBridge_Bulk.WCH51) hidBridge_Bulk, Bulk transfer to control LED.<br>
  [CDC Template](https://github.com/jmysu/mBusSTM32USB/tree/main/firmware/PlatformIO.MCS51/cdcTemplate.WCH51) cdcTemplate, A cdc-serial enabled template project with touch key!<br>
  [CDC CMDs](https://github.com/jmysu/mBusSTM32USB/tree/main/firmware/PlatformIO.MCS51/cdcCMD.WCH51) cdcCMDs, A cdc-serial Commander!<br>
>
> <img src="https://github.com/jmysu/mBusSTM32USB/blob/main/pic/BlinkyUSBcapture.jpg" width=30%> &emsp; <img src="https://github.com/jmysu/mBusSTM32USB/blob/main/pic/cdcCMDs.jpg" width=50%>


 <br>
 <br>

**Update** as of 0715-2024 :speaker:
>- Update circuit layout in hardware. <br>
>- Add more CH55x USB projects (USB Control/Interrupt/Bulk transfer w/ PlatformIO-WCH51) in firmware folder. <br>
>  &emsp; Also attached the pyUSB Host test jig for individual testing in each folder (NEED _libUSB_ as USB driver). <br>
>  &emsp; Finally, add the HID+CDC project that monitoring HID traffics with USB-CDC serial.<br>
>
>    <img src="https://github.com/jmysu/mBusSTM32USB/blob/main/pic/mBusSTM32CH55x_0715Top.jpg" width=40%>&emsp;&emsp;&emsp;
>    <img src="https://github.com/jmysu/mBusSTM32USB/blob/main/pic/mBusSTM32Ch55x_0715Bottom.jpg" width=40%>
>
> <br>  
>
>- The CDC+HID project **cdcHID-Mon** had been kept into PlatformIO folder, _Take a look_ :eyes: [projects folder](https://github.com/jmysu/mBusSTM32USB/tree/main/firmware/PlatformIO.MCS51)<br>
>  Thanks USB-IAD, finally combined HID&CDC into one device w/ [IAD](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/usb-interface-association-descriptor) <br>
>
>   <img src="https://github.com/jmysu/mBusSTM32USB/blob/main/pic/cdcHID0716busHund.jpg" width=40%>&emsp;&emsp;&emsp; <img src="https://github.com/jmysu/mBusSTM32USB/blob/main/pic/cdcHID0716.jpg" width=50%>      <br>
>   Test with "Bus Hound"(left), "pyUSB"(right) (Need _libUSB_ driver)<br>
><br>

 
❗Attention❗<br>
>_The CH55x series chip are **made in China**! Do **NOT** recommend to beginners, as there is **LITTLE** English info available._
><br>

---
## Reference: <br>
[Blinklabs ch554 SDCC Examples](https://github.com/Blinkinlabs/ch554_sdcc/tree/master/examples) <br>

 
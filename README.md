
# Unlock Modem ZX297520V3 (Rabit CPE XR)
Unlock step by step for ZX297520V3-Based Devices
Modem used for this steps is **Rabit CPE XR** with Firmware version **AP100LSW1.0_BC_RABIT_SL_V01.01.02P42U28_02**
**=Do With Your Own Risk=**
Preparation:
 - SIM Cards for testing
 - Writedown your current IMEI, just to be safe
 - Prepare another IMEI for unlock
 - Just Internet Browser, easier on PC, you could do it on mobile too

Steps :
 1. Log in to your modem, mine use this address http://192.168.100.1/
 2. Access this website on another tab https://cwithw.github.io/zxic_suanhao/gaichuan.html and **do not close it**
 3. Access this address for enable AT Command and switch cell card http://192.168.100.1/goform/goform_set_cmd_process?goformId=ALK_EXC_AT_CMD1&AT_CMD1=ZCARDSWITCH%3D0
 4. Enable debug mode by access this address (choose one):
>Debug Mode 2 http://192.168.100.1/goform/goform_set_cmd_process?goformId=SET_DEVICE_MODE&debug_enable=2
> 
>Debug Mode 1 http://192.168.100.1/goform/goform_set_cmd_process?goformId=SET_DEVICE_MODE&debug_enable=1
4. Access this address for reboot the device http://192.168.100.1/goform/goform_set_cmd_process?goformId=REBOOT_DEVICE
5. After the device reboot, switch to tab https://cwithw.github.io/zxic_suanhao/gaichuan.html
><img width="926" height="316" alt="Screenshot from 2026-12-17 11-05-18" src="https://github.com/user-attachments/assets/d5ef7bec-1c3f-4f30-bb93-4f64acd7b2af" />

6. Enter your target IMEI (IMEI you prepare before hand)
7. And Proceed

F.A.Q

 - Q : The IMEI is change, but I cannot connect to Internet.
 - A : Make sure you using right APN for your operator, and turn off/unplug your modem power for 30-60 sec, then turn on/plug in

Credits : 
https://post.smzdm.com/p/a305v2er/
[CwithW](https://github.com/CwithW)
[Sidiq Nur Hidayat](https://www.facebook.com/SidiqNurH.14/)

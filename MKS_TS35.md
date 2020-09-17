# How to buy
  - [MKS TS35 on Aliexpress](https://www.aliexpress.com/store/group/Robin-Series/1047297_515236210.html)

# Motherboard connect
  - MKS TS35 connect to MKS SGEN_L V1 by EXP1/EXP2 interface.

# Marlin firmware setting
  - Use MKS SGEN_L V1 path [MKS TS35 for MKS SGEN_L marlin](https://github.com/makerbase-mks/MKS-SGEN_L-V2/blob/master/Firmware/Marlin-bugfix-2.0.x-MKS%20TS35%2BSGEN_L%20V2/Marlin-bugfix-2.0.x.rar), you only setting default_envs and MOTHERBOARD.
  - Platformio.ini file
    - default_envs = LPC1768
    
  - Configuratio.h file
    - Setting: #define MOTHERBOARD BOARD_MKS_SGEN_L
   
  - Compile marlin firmware and **.pio->build->LPC1768** copy firmware.bin to TF card and insert motherboard update it

# TEST
  - You can touch it and operating, display like this:
  ![MKS_SGEN_L_TS35](https://github.com/makerbase-mks/SGEN_L/blob/master/Hardware/Image/MKS_SGEN_L_TS35.png)
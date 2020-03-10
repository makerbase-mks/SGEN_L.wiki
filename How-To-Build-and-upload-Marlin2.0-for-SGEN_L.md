# How to Build Marlin2.0 by platformio and update firmware
  - Open platformio.ini file, set default_envs = LPC1768
  ![1-LPC1768](https://github.com/makerbase-mks/SGEN_L/blob/master/Picture/1-LPC1768.png "1-LPC1768")
  - Open configuration.h file, set board as MKS SGEN_L
  ![2-SGEN_L](https://github.com/makerbase-mks/SGEN_L/blob/master/Picture/2-SGEN_L.png "2-SGEN_L")
  - Build firmware
  ![3-build](https://github.com/makerbase-mks/SGEN_L/blob/master/Picture/3-build.png "3-build")
  - Build done
  ![4-build_done](https://github.com/makerbase-mks/SGEN_L/blob/master/Picture/4-build_done.png "4-build done")
  - Copy firmware.bin to TF card, inset MKS SGEN_L board, reset or repower uptade firmware.(firmware.bin path ".pio\build\LPC1768")
  ![5-copy_bin](https://github.com/makerbase-mks/SGEN_L/blob/master/Picture/5-copy_bin.png "5-copy bin")

# Note
- Board power support DC12-24V input,please make sure that the positive and negative poles of the power supply are correct before powering on. otherwise,  the motherboard may be damaged easily.
- Thank you for using MKS products. If you have any questions during use, please contact us in time and we will work with you to solve it.
- For more product dynamic information and tutorial materials, you can always follow MKS's Facebook and GitHub and YouTube. Thank you!
![](https://github.com/makerbase-mks/MKS-Robin-Nano/blob/master/hardware/Image/MKS_FGA.png)
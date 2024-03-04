# **RaveOS Wiki: Tuning-SET**

You need to save the changes on the form and on the Tuning tab after entering the data in SET. Click **Save** button for it. Use the **Save&Apply** button to apply the entered changes and restart mining.

Attention! "**oc -sleep ...** " and "**oc ...** "- these are two different commands. Each command must be entered from a new line.
# 
![image](https://github.com/raveos-foundation/raveos.github.io/assets/160477488/6ac17870-3a25-4208-9210-1ea2957bd503)

# **Functionality of the overlock oc**
You can apply an overclock out via the Execute field. (Set button on the Tuning tab):

Example: **"oc -cclk=1070 -mclk=2050 -cvddc=780 -mvddc=800 -tt=65 -fan=80"**

The command must always start with **"oc"**. The **oc** parameter in **SET** must be only one
## **Available arguments for "oc ...":**
-fan= - Fan speed (if the autofan is turned off). Example: -fan=80

-fanmin= - the minimum allowed fan value when the autofan is turned on. Example: -fanmin=0

-fanmax= - the maximum allowed fan value when the autofan is turned on. Example: -fanmax=100

-tt= - Target temperature (if autofan is enabled). Example: -tt=65

-ttm= - Target memory temperature (if autofan is enabled). Works for AMD Vega/Navi chips and Nvidia GDDR6X GPUs. If set different from 0, -tt is ignored! Example: -ttm=80

-wh= - Watchdog by hashrate at the GPU level (h/s). Example: -wh=30000000 (30Mh/s)
### **AMD only**
-cvddc= - Core voltage in mV (AMD only). Example: -cvddc=800

-mvddc= - Voltage of the memory controller in mV (AMD only). Example: -mvddc=800

-socvddmax= - Maximum SOC voltage in mV (only for Navi10, Navi14). Example: -socvddmax=800

-gfxvddmax= - Maximum GFX voltage in mV (only for Navi10, Navi14). Example: -gfxvddmax=800

-socclkmax= - Maximum SOC frequency in Mhz (only for Navi10, Navi14). Example: -socclkmax=800

-gfxclkmax= - Maximum GFX frequency in Mhz (only for Navi10, Navi14). Example: -gfxclkmax=800

-lp=1 - Reduces consumption on AMD RX 6xxx series by 20-30W (only for Navi21, Navi22)
### **NVIDIA only**
-cclk= - Core frequency in Mhz (for Nvidia - frequency offset). Example: -cclk=100

-mclk= - Memory frequency in Mhz (for Nvidia - frequency offset). Example: -mclk=1000

-pl= - Consumption limit in watts (only for Nvidia). Example: -pl=100

-fixclk= - Sets a fixed core frequency on the 16th, 20th and 30th Nvidia series (Experimental option! In some cases, it may help reduce consumption). Example: -fixclk=800

-fixpstate=1 - Disable the switching of CUDA and OpenCL drivers to the PState2 mode. Analogous to the option CudaForceP2State=off on Windows in Nvidia Inspector app. !!ATTENTION!! Global setting, applied to ALL maps (Experimental option! Enables the ability to set higher memory frequencies)

-led= - controls the logo illumination on some Nvidia cards. Default: 0. Valid range is 0-100. Example: -led=0 (off)
# **Delayed overclock oc -sleep**
In order to use this function, you must specify in **Set**: **oc -sleep=X ...**

where **X** is the quantity of seconds after starting the miner after which the parameters will be applied

The command should always start with "**oc -sleep=X**". The **oc -sleep=X** parameter in **SET** must be only one

Example: **"oc -sleep=100 -cclk=1070 -mclk=2050 -cvddc=780 -mvddc=800"**
## **Available arguments for "oc-sleep ..."**
-sleep= - The number of seconds after starting the miner, after which you need to apply the overclock. Example: -sleep=120
### **AMD only**
-cvddc= - Core voltage in mV (AMD only). Example: -cvddc=800

-mvddc= - Voltage of the memory controller in mV (AMD only). Example: -mvddc=800

-socvddmax= - Maximum SOC voltage in mV (only for Navi10, Navi14). Example: -socvddmax=800

-gfxvddmax= - Maximum GFX voltage in mV (only for Navi10, Navi14). Example: -gfxvddmax=800

-socclkmax= - Maximum SOC frequency in Mhz (only for Navi10, Navi14). Example: -socclkmax=800

-gfxclkmax= - Maximum GFX frequency in Mhz (only for Navi10, Navi14). Example: -gfxclkmax=800
### **NVIDIA only**
-cclk= - Core frequency in Mhz (for Nvidia - frequency offset). Example: -cclk=100

-mclk= - Memory frequency in Mhz (for Nvidia - frequency offset). Example: -mclk=1000

-pl= - Consumption limit in watts (only for Nvidia). Example: -pl=100


## **Attachments:**
` `[image2021-3-18_16-11-28.png](attachments/2293794/2293917.png) (image/png) 


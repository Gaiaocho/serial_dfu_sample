Overview
********

Enable Firmware Updates on your embedded product running on Zephyr. 
Use MCUboot  and the Simple Management Protocol (SMP) 
to ship field Updates to your devices. 
Here is an example using a NXP FRDM MCXN236, MCUboot, MCUmgfSMP. 

Requirements
************

Your board must:

#. Use the FRDM MCXN236 or a board with a mcuboot port.
#. A led to indicate serial recovery 
#. A button or a GPIO to engage serial recovery incase one is 
   using a gateway device to receive the Firmware updates from 
   some cloud system
#. You will need to generate a signing key and set it using the 
   sysbuild config option, the key here is throw away key

Building and Running
********************

Follow the walkthrough [here](https://gaiaochos.com/embedded%20systems/Firmware-Updates-Over-Serial/)




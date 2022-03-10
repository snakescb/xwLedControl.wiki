# Order your own Hardware

## JLCPCB
The  JLCPCB service is a PCB and assembly company in China. You can order fully assembled PCB's from JLCPCB, without any specialized knowledge and with no software tools required other than your web browser. Both, PCB and assembly are done in excellent quality, in very exceptional cases a part needs to be resoldered, which can happen in any assembly process in any company. 

You can order in multiple of 5 PCB's only, so your minimum order quantity is 5. The price per boards drops significantly the more PCB's you order, as there is a one time cost involved for components sourcing and handling fees, and shipping of course. However, the price is very decent, and normally the price per board is dictated by the components cost, not the PCB or assembly cost.

JLCPCB is sourcing the components from LCSC, one of the biggest electronic parts source in China. Nevertheless, not always every part required is available. In the design I tried to use as many "basic" components as possible, as they are normally on stock. Some components, like the microcontroller or the mosfets, are more dedicated parts and may be out of stock. When you order the PCB at JLCPCB, you will directly see, if all the components are available or if some are missing.

After order, PCB's normally arrive within 2 weeks.

## Order process
* You need a JLCPCB account to use their assembly service. If you do not have one, create one [here](https://passport.easyeda.com/#/register?response_type=code&client_id=739ad3c2c22d424b9b2173a3737481af&redirect_url=https%3A%2F%2Foshwlab.com%2Flogin&state=1646902668&from=easyeda&scope=all)
* Open the shared EasyEDA project for the device you want to order: [xwLedControl](https://oshwlab.com/luethich80/xwlightcontrol)
* Click on "Open All In Editor" button, which will open the latest version of board schematic and layout in the EasyEDA editors in your browser
* If you are in the layout editor, click the "PCB Fabcrication File (Gerber)" button
* Click "Yes, Check DRC", which will make sure there are no defects in the layout 
* When the DRC check is OK, click the "One-Click Order PCB/SMT" in the window that opens
* The system is now uploading the board data to the order system. Sometimes you need to login first, and then repeat the 3 steps before
* Change the PCB quantity according your needs, the rest of the settings should be ok
* Make sure "SMT Assembly" is enabled, select "Assembly Top Side" and "Tooling Holes added by JLCPCB", then click "Confirm"
* The system will upload the Bill of Materials and Pick and Place files automatically, when done, click "Next"
* In the next screen, the system will check if all the required parts can be sourced. If you don't see an "inventory shortage" message, all parts are available, and you can click "Next" to see the final price and finish your order

# Prepare your own Hardware
## USB Configuration
The USB Controller on the boards needs to be configured on a new board, so it can control the Reset and Boot0 pins of the microcontroller, required for firmware download. The configuration can be stored on the chip using the official Scilabs software.
* Download and install [Scilabs Simplicity Studio ](https://www.silabs.com/developers/simplicity-studio)
* When installed and running, connect the xwLedControl to the PC, and it will be recognized by Simplicity Studio
* Download the usb configuration from [here](https://github.com/snakescb/xwLedControl/tree/main/Firmware/usbconfig)
* Open the configuration in Simplicity Studio, and write it to your device

## Firmware installation
One the USB configuration is done, you can install the device firmware through the Firmware tab in the xwLedConfigurator





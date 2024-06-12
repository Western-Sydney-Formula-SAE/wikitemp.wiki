MCUXpresso is a full IDE that serves the purpose of specialized embedded systems development. This IDE is crucical for building RTOS programs. 

This document will guide you through the setup of MCUXpresso and getting setup with your first project.

## Steps
**1:**
Go to this Link: 
https://www.nxp.com/design/design-center/software/development-software/mcuxpresso-software-and-tools-/mcuxpresso-integrated-development-environment-ide:MCUXpresso-IDE

You will need to create an account with NXP the provider of MCUXpresso. 

**2:** 
After creating an account click on the downloads button on the article's banner. This will guide you down the page to a downloads area. Click the download button. 

**3:** 
This will bring you to a page holding current and past versions of MCUXpresso, for this guide we will be downloading the latest (11.9.1). Click on the description hyperlink for your respective version to continue. 

**4:** 
You will be able to select your Operating System version here. This guide will be following the Windows version however linux and MacOS are available. 

**5:** 
Upon finsihing the download you will have an executable file in your respective downloads folder. 

**6:**
Open the installer and follow the next few options. 
    - Agree to EULA 
    - Next 
    - Choose Install location
    - debug driver info. If prompted install accordingly
    - Select start menu Folder 
    - Make shortcuts for users
    - Hit install and wait. Ensure you have a stable internet connection 

**Quick Note** 
MCUXpresso creates projects for architecture specific MCUs and development boards. This example will continue using the Teensy 4.1 for MCU identifiers

If you are using a different MCU or development board look to your infomation sheet for MCU identifiers and/or on the physical board for an identification code for your choosen MCU. 

Apart from these identifiers the rest of the guide will remain consistent for setup of a basic ThreadX RTOS embedded project. 

**7:**
Once MCUXpresso has finished its install you may be prompted to install drivers. These are necessary so hit Install. 
These are for drivers concerning ports, USB, and various middlewares so they are needed. 

**8:**
Once MCUXpresso and all neccessary drivers are installed a Completing the wizard screen will show. 
Hit Finish 

MCUXpresso is fully installed now and the setup of a new project can begin. 

Upon opening MCUXpresso for the first time you're met with four ooptions in the middle of your screen. 
   - Download and Install SDK 
   - Create a New C/C++ Project
   - Import SDK Examples
   - Import from Application Code Hub

For this guide we will be selecting **Download and Install SDKs**
This will open a new window. 

**9:**
It may take some time for the avaliable SDKs to load, when they go select Processors at the top of the list's window. 

Navigate until you find MIMXRT1062xxxxB, this is the processor for the Teensy 4.1. If you're using another processor then select your relevant processor.
Click: 
Install -> Select all -> Trust install. 

**10:** 
Once your processor files are installed the welcome screen should open again. 

From here select **Create a New C/C++ Project** -> Go straight to wizard. 


**11:**
Under the target section on the left hand side of the screen you should see your installed processor in this case **MIMXRT1062xxxxB**

Select this processor and hit next.


**12:**
You should see a new screen now. 

Going left to right. 
Device Package should be: **MIM SXRT1062DVJ6B**
Board: No selection since teensy isn't directly supported hence why we build for the processor. 
Project Type: Pick what is relevant to your project, for this guide choose **C++ Project**
Project Options: No need to edit this leave as it



**13:**
Now we need to include our RTOS files. 

Underneath the project setup options There should be a components area. 

Thread X is under: Operating Systems -> RTOS -> Azure RTOS ThreadX

Select Azure RTOS ThreadX the left hand side box should be blue upon selection. 

If you have any other drivers to include this is the time to find and include them before project creation. 


**14:** 
Hit finish and wait for your project to be created.

Upon creation you can't build straight away for a C++ project. 
There will be an issue on build for include tx_user.h 
Under current understanding this header does nothing so we can safely comment it out. 


Navigate to inc under 
azure-rtos/threadx/ports/cortex_m7/gnu/inc/tx_port.h

Should be line 78 in tx_port.h comment it out and you should be able to build your project





This is the end of MCUXpresso setup guide, ThreadX programming and Teensy deployment will be covered in future guides.








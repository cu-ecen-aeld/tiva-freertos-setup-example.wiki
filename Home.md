# FreeRTOS Setup on TIVA example
This page will guide you to build and run your first project on TM4C123GXL TIVA board running FreeRTOS

## Step 1
Create a new account on Texas Instruments website - http://www.ti.com/ if you are a new user, else login to the already existing account:
![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_1.png)

For already existing account fill in the details as seen below:
![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_2.png)

## Step 2
Download Code Composer Studio (CCS) from : http://software-dl.ti.com/ccs/esd/documents/ccs_downloads.html#code-composer-studio-version-8-downloads
![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_3.png)

Select the version 8.3.0.00009 and select the best suitable option for you depending on the operating system used by your machine.
Wait for the zip file to be downloaded on your machine. 

## Step 3
Unzip the downloaded file in step 2 and run the ccs setup application file
![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_4.png)

![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_5.png)

## Step 4
Click on Continue
![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_6.png)

![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_7.png)

Click Next
Select your development board as seen below
![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_8.png)

Click next
Finish the setup

![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_9.png)

![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_10.png)

## Step 5
Install TivaWare SW-TM4C-2.1.4.178.exe from http://software-dl.ti.com/tiva-c/SW-TM4C/latest/index_FDS.html

![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_11.png)

To install the above file please fill the form below

![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_12.png)

On filling the form, you will be approved to download the file

![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_13.png)

![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_14.png)

![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_15.png)

## Step 6

The final step is to install necessary drivers 
a. Go to http://www.ti.com/tool/stellaris_icdi_drivers and download the Stellaris ICDI drivers 
b. Extract the driver files from Stellaris ICDI 
c. Plug in the LaunchPad into the USB port of the PC
d. Go to http://www.ti.com/lit/ml/spmu287c/spmu287c.pdf and follow the driver installation guide
e. Check out the device manager in the Control panel

You can see the device being added as seen in the image below:

![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_16.png)

## Step 7

Get started with the basic code:
a.(Preferred) Follow the path: View -> Resource explorer -> Software-> tm4c arm cortex-> development tools -> ek-tm4c123gxl ->examples -> FreeRTOS demo
Build your first project using this sample code

OR

b.Open CCS -> File -> Import -> C/C++ -> CCS Projects

![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_17.png)

Click on Browse
Local Disk (C:) -> ti -> TivaWare_C_Series-2.1.4.178 -> examples -> boards -> ek-tm4c123gxl -> freertos_demo

![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_18.png)

## Step 8

Select the options in the IDE in the following order:
a.Build ‘Debug’ for project ‘project name’
b.Debug ‘project name’
c.Resume
FUNCTIONAL UART with sample code

![image](https://github.com/cu-ecen-5013/tiva-freertos-setup-example/blob/master/Setup_Images/Image_19.png)




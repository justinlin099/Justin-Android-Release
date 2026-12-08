# Step by Step Guide for SO-02K Bootloader Unlocking (Xperable)
Since many think the original guide from Xperable is not that easy to understand, here's a step by step guide for the beginners.
## 1. Download the Files
[Xperia Firmwares](https://archive.org/download/xperia-firmware/%E5%9B%BD%E5%86%85%E7%89%88Xperia/Xperia%20XZ1%20Compact/)
> Download SO-02K_47.1.F.1.105_1311-8845_R14B.ftf (Stock Oreo)	and SO-02K_47.2.B.5.38_1311-8845_R11C.ftf (Latest Pie)
[NewFlasher](https://xdaforums.com/t/tool-newflasher-xperia-command-line-flasher.3619426/)

## 2. Remove the Google Account from your SO-02K
To prevent conflict with the FRP lock when you downgrade the firmware.

## 3. Unzip the .ftf firmware file using 7-zip
<img width="1958" height="610" alt="image" src="https://github.com/user-attachments/assets/becfd084-d1c5-446c-b12c-b81684614fb4" />

## 4. Copy the files in new flasher zip into the firmware folder
It should look something like this:
<img width="1380" height="1482" alt="image" src="https://github.com/user-attachments/assets/d2ac50cc-eb3e-4ae0-94cb-00a5336b7d01" />

## 5. Power off the phone, and press and hold the Vol- button while you plug in your phone into your computer
You'll see your LED light turns green, then you could release the button.
> If the green LED light doesn't show up, try changing a USB-C cable or port.

## 6. Open the new flasher in the firmware folder
You should be prompted with this:<img width="2350" height="670" alt="image" src="https://github.com/user-attachments/assets/503fee45-521c-4cbd-8816-a6e5ac1290ae" />
Press 'Y' if you haven't install the driver and then intall the driver, Press 'n' if you have installed the driver.

<img width="2350" height="670" alt="image" src="https://github.com/user-attachments/assets/38f516d9-1899-4d65-b6a6-2faf5ae6d40e" />
Press 'a' to reboot to android when done.

<img width="2350" height="670" alt="image" src="https://github.com/user-attachments/assets/ae9eaa8e-eff6-456d-a605-5c24728df9f2" />
It's recommended to dump the trim area first. When you done dumping the trim area, redo everything again from step 5 then start flashing.

<img width="2350" height="1226" alt="image" src="https://github.com/user-attachments/assets/c863e695-1ced-45bc-9dd7-cefedfe1b419" />
Waiting for it to flash the Android 8 Oreo firmware back.


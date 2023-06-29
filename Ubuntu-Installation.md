# Installation
This is how I installed Ubuntu 20.04 on an external SSD.

## Step 0. Preparation
What you will need (What I used):
* USB drive with 8GB+ memory (SanDisk 512GB)
* Windows Desktop/Laptop (LG Gram)
* SSD drive (WD My Passport SSD 1TB)

## Step 1. Create a bootable Ubuntu 20.04 LTS USB drive
Reference: [How to Create a Bootable Linux USB Flash Drive, the Easy Way](https://www.howtogeek.com/1261/create-a-bootable-ubuntu-usb-flash-drive-the-easy-way/)
1. Download an ISO file of the version of Ubuntu you want from [Ubuntu’s download page](https://www.ubuntu.com/download/desktop).
2. Download [Rufus](https://rufus.ie/en/) and run it on your Windows PC.
3. Connect the USB drive and select it in the Device box in Rufus.
4. Select your downloaded ISO file.
5. Click the "Start" button and create a bootable USB drive.

## Step 2. Boot Ubuntu using the bootable USB drive
1. Turn off your computer.
2. Connect the bootable USB drive.
3. Turn on the computer and get into the BIOS.
4. Choose the bootable USB drive to boot the computer.
5. Choose "Ubuntu (safe graphics)".
6. Choose "Try Ubuntu".

## Step 3. Install Ubuntu on the external SSD
1. Connect the external SSD.
2. Start Gparted to find out how the external SSD is identified (ex. /dev/sbd).
3. Close Gparted.
4. Start "Install Ubuntu" by the shortcut on the desktop.
5. Install Ubuntu on the external SSD. Make sure the external SSD is selected.

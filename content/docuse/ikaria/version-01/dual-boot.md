---
date: 2026-12-24T09:00:00+07:00
title: "Dual Boot Instalation"
sorts: 2
heros:
    lead_bold: Learn by Doing,
    lead_base: Not Just Watching
    feat:
        darks: guides-light.png
        light: guides-light.png
    action_1:
        name: Konten
        icon: ph-rocket-launch
        link: https://test.com
    action_2:
        name: Pengelola
        icon: ph-users
        link: https://test.com 
    init: init 5
    peel: Baca dan diskusikan
    desc: Panduan praktis yang mudah diikuti, mulai dari pengaturan dasar hingga tips   penggunaan harian di Radova Linux.
owner: gibran-zizzami
description: "Daftar rilis resmi Radova Linux berbasis chapter kepulauan Jepang dengan dukungan LTS dan pembaruan keamanan bulanan."
---

## Preparation
Before installing Linux Radova, you must first disable BitLocker or Windows Device Encryption on your Windows system. This is important to prevent potential encryption-related issues when configuring partitions for the Linux Radova installation.
First, open the Start menu (Windows icon) and select Settings (gear icon). Alternatively, you can press the Windows + I keyboard shortcut to open Settings directly.
![bitlocker 1](bitlocker-1.png)

Next, navigate to the Privacy & security menu. Click Privacy & security on the left-hand panel to access the available security settings.
![bitlocker 2](bitlocker-2.png)

Then, find the Device encryption option. Scroll down to the Security section and click Device encryption.
![bitlocker 3](bitlocker-3.png)

Change the Device encryption toggle from On to Off to disable the encryption feature.
![bitlocker 4](bitlocker-4.png)

After disabling BitLocker or Device Encryption, wait until the decryption process is completely finished before proceeding with the installation. You can then move on to the next step.
Next, download the Linux Radova ISO file, which will be used to create a bootable USB flash drive. Visit the official Linux Radova website: [Radova](https://radova.org/). Click the Download button to start downloading the ISO file.
![link download](link-download.jpeg)

Once the ISO file has been successfully downloaded, you need to transfer it to a USB flash drive so it can be used to install Linux Radova. To do this, download the Rufus application from its official website: [Download Rufus](https://rufus.ie/en/), then click the download button.
![rufus 1](rufus-1.png)

After opening the Rufus download page, find the file named rufus-4.16.exe and click it to start downloading. Wait until the download process is complete before proceeding to the next step.
![rufus 2](rufus-2.png)

Once the download is complete, open the Rufus application by running the downloaded file. The application interface should look similar to the image below. Next, click the SELECT button to choose the ISO file.
![rufus 3](rufus-3.png)

Next, locate the Linux Radova ISO file on your computer. Select the file and click Open to load it into the Rufus application.
![rufus 4](rufus-4.png)

After selecting the ISO file, locate the Partition Scheme section. Select GPT as the partition scheme. Make sure this setting is compatible with your device's UEFI boot mode.
![rufus 5](rufus-5.png)

Before creating the bootable USB, review all the settings in Rufus. Make sure the selected ISO file and partition scheme match the instructions shown in the image. If everything is correct, click START to begin creating the bootable USB.
![rufus 6](rufus-6.png)

After clicking START, Rufus will display a dialog asking you to select the ISO writing mode. Choose the first option, Write in ISO Image mode (Recommended), and then click OK. This process will erase the existing contents of the USB flash drive and prepare it as Linux Radova installation media.
![rufus 7](rufus-7.png)

Next, Rufus will display a warning informing you that all data stored on the USB flash drive will be deleted during the bootable USB creation process. Make sure there are no important files remaining on the flash drive. If you are ready to continue, click OK.
![rufus 8](rufus-8.png)

## Step 1: Enter the Installation Menu
After creating the bootable USB, connect the USB flash drive to the computer or laptop where you want to install Linux Radova. Turn on or restart your device and enter the boot menu. Select your USB flash drive as the boot device to launch the Linux Radova installation environment.
![tampilan awal](tampilan-awal.jpg)

Once the boot process is successful, the Linux Radova installation menu will appear. Wait a few moments until the system finishes loading and displays the installation environment, as shown below.
![tampilan saat masuk](tampilan-saat-masuk-ke-instalasi.jpg)

## Step 2: Run the Installation Command
After entering the installation environment, you will see a terminal interface where you can execute commands. Type the following command `radova-install` Press Enter on your keyboard to start the Linux Radova installation process.
![ketik radova install](ketik-radova-install.jpg)

## Step 3: Select the Installation Location
After running the `radova-install` command, the installer will ask you to select the storage location where Linux Radova will be installed. Find and select the Unallocated space that you previously created using Windows Disk Management. This space will be used as the installation location for Linux Radova, allowing you to keep your existing Windows installation. Make sure you select the correct storage space. Do not select your Windows partition or any other partition containing important data, as choosing the wrong partition may result in data loss.
![pemilihan free space](pemilihan-free-space-dual-boot.jpeg)

## Step 4: Create a Username
After selecting the installation location, the next step is to create a username for your Linux Radova account. This username will serve as your account identity whenever you log in and use the operating system. Enter your preferred username in the provided field.
![input username](input-username.jpg)

The following image shows an example of how to enter your username.
![contoh input username](contoh-input-username.jpg)

## Step 5: Create a Password
After entering your username, you will be asked to create a password for your Linux Radova account. Enter your preferred password and press Enter to continue. Do not worry if the characters you type are not displayed on the screen. This is normal behavior in Linux terminal environments and is not an error or system malfunction.
![input password](input-password.jpg)

## Step 6: Set a Hostname
After creating your password, you will be asked to set a hostname. A hostname is the name used to identify your computer, particularly when connecting to a network or running various system services. You are free to choose any hostname you prefer. It is recommended to use a short and easy-to-remember name.
![input hostname](input-hostname.jpg)

The following image shows an example of how to enter a hostname.
![contoh input hostname](contoh-input-hostname.jpg)

## Step 7: Select a Keyboard Layout
The next step is to select the keyboard layout that will be used in Linux Radova. A keyboard layout determines how the keys on your keyboard are mapped and interpreted by the operating system. Browse the available options by scrolling through the list until you find the layout that matches your keyboard. If you are using a standard QWERTY keyboard, select the appropriate layout.
![pemilihan country](pemilihan-country.jpg)

## Step 8: Select a Region
After selecting your keyboard layout, you will be asked to choose your region. This setting helps configure the system according to your geographical location. Scroll through the available options until you find the country or region that matches your location. Select the appropriate region to continue.
![pemilihan region](pemilihan-region.jpg)

## Step 9: Select a City
Next, select the city that matches your current location. This setting is used to configure the system's time zone. Browse the available list and select the appropriate city to proceed with the installation.
![pemilihan kota](pemilihan-kota.jpg)

## Step 10: Review and Confirm Your Settings

After entering all the required information, the installer will display a summary of your configuration settings. Review all the information carefully, including your username, hostname, keyboard layout, region, and city. If any information is incorrect, type no to return and make the necessary changes. If all the information is correct, type yes to confirm your settings and continue with the installation process.
![konfirmasi data](konfirmasi-data.jpg)

After confirming your settings, the Linux Radova installation process will begin automatically.Wait until the installation is complete. The time required may vary depending on your computer's hardware specifications and storage speed.
![tampilan selesai install](tampilan-jika-sudah-selesai-install.jpg)

Once the installation is complete, Linux Radova will be successfully installed on your computer or laptop. Follow any final instructions displayed by the system to complete the installation. If prompted, restart your device. After restarting, you can select Linux Radova from the boot menu to start using your new operating system.

## Enjoy Using Linux Radova!
Installing Linux Radova is not as difficult as it may seem. By following each step in this guide carefully, you can install Linux Radova on your own computer. Now, it is time to explore a new experience with Linux Radova. Happy exploring, and enjoy using Linux Radova!

---

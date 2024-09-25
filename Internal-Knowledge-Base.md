### Connect XBox Controllers via Dongle
https://github.com/medusalix/xone

1. Run the following commands:
   ```bash
   sudo apt install dkms
   sudo apt install cabextract

2. Unplug XBox devices.

3. In GitHub folder, run the following commands:
```
git clone https://github.com/medusalix/xone
cd xone
sudo ./install.sh --release
sudo xone-get-firmware.sh
```

At some point, it will ask you to create an MOK password. Just use buzzblimps.


4. Reboot the computer.
5. When MOK management screen appears, select Enroll MOK (arrow keys and ENTER).
6. You should see "View key 0" and "Continue". Select Continue.
7. Select Yes.
8. Type in password and press ENTER.
9. Select Reboot.
10. Delete xone directory you created.

### OpenCV Uninstallation Guide
```
sudo rm /usr/local/bin/opencv*
sudo rm /usr/local/bin/setup_vars_opencv4.sh
sudo rm /usr/local/lib/libopencv*
sudo rm -rf /usr/local/lib/cmake/opencv4
sudo rm -rf /usr/local/include/opencv4
sudo rm -rf /usr/local/share/opencv4

sudo apt-get install --reinstall libopencv-contrib4.5d libopencv-core4.5d
```


### G16 Laptop Ubuntu BIOS and Drivers Compatibility Fix
1. Add the PPA repository for the 6.1 oem image:
``` 
sudo add-apt-repository ppa:canonical-kernel-team/ppa2
sudo apt update
```
2. Remove old NVIDIA drivers:
```
sudo apt-get remove --purge '^nvidia-.*'
sudo apt-get remove --purge '^libnvidia-.*'
sudo apt-get remove --purge '^cuda-.*'
```
3. Install the 6.1 oem image:
```
sudo apt-get install linux-image-6.1.0-1036-oem linux-headers-6.1.0-1036-oem linux-tools-6.1.0-1036-oem
sudo update-grub
```
4. Reboot into the **GRUB Boot Loader Menu** and select **Advanced options for Ubuntu**
5. Select the 6.1-oem kernel (non-recovery mode)
6. Once booted, you will have to clean up a few files and packages from the previous kernel:
	1. First, run `uname -r` to confirm that you are using the correct kernel
	2. Find the other installed linux kernels using `dpkg --list 'linux-image-*' `
	3. Then run the following to remove said previous kernel:
	```
	sudo apt remove linux-image-6.8.0-45-generic linux-headers-6.8.0-45-generic linux-tools-6.8.0-45-generic
	sudo apt autoremove --purge
	```
	Where 6.8.0-45-generic is to be replaced with the version to remove *THIS STEP IS VERY IMPORTANT SO MAKE SURE YOU REMOVE THE EXACT VERSION YOU PREVIOUSLY HAD ON THE LAPTOP*
7. Next, run `sudo update-grub` to reflect these changes.
8. Further, reboot the laptop making sure that 6.1 is now the only option (or 1 of 2~3) in the GRUB advanced boot options.
9. Boot up back into Ubuntu
10. Add NVIDIA driver back:
	1. Update PPA repos:
	```
	sudo apt update && sudo apt upgrade -y
	sudo add-apt-repository ppa:graphics-drivers/ppa
	sudo apt update
	``` 
	2. Install the driver:
	```
	sudo ubuntu-drivers autoinstall
	```
	3. Reboot and then run `nvidia-smi` to ensure that the driver works as expected

#### Updates if starting from fresh Ubuntu 22.04 LTS image
* If Dell BIOS 1.17+ is installed, the laptop will crash immediately upon boot, so recovery mode will be needed until the final step. But, it ships with Kernel 6.8.0-45 so most of the steps still apply. Just run everything from the root shell after enabling networking and (ideally) plugging in an ethernet cable connected to the internet.
* In addition to step 2, **all** installed NVIDIA components must be purged from the system. You can do this by running
```
apt list --installed | grep nvidia
```
and then manually running
```
apt remove --purge [PACKAGE_NAME]
```
on each entry that shows up in the list. Once this is complete, run
```
apt install linux-headers-$(uname -r)
```
to grab the correct kernel headers.
* ~~A couple of changes are needed for Step 10. Instead of installing nvidia-driver-555 using apt, simply run~~
```
ubuntu-drivers autoinstall [just kidding, this is still broken :(]
```
Finally, we're going to blacklist the nouveau driver using
```
bash -c "echo blacklist nouveau > /etc/modprobe.d/blacklist-nvidia-nouveau.conf"
bash -c "echo options nouveau modeset=0 >> /etc/modprobe.d/blacklist-nvidia-nouveau.conf"
update-initramfs -u
```
Reboot and check `nvidia-smi` as before.

References:
1. https://www.geekersdigest.com/how-to-downgrade-to-a-lower-kernel-version-in-ubuntu-linux/
2. https://www.groovypost.com/howto/how-to-downgrade-the-kernel-in-ubuntu/
3. https://launchpad.net/~canonical-kernel-team/+archive/ubuntu/ppa2
4. https://ubuntuhandbook.org/index.php/2024/08/install-nvidia-555-ubuntu/
5. https://ubuntu.com/server/docs/nvidia-drivers-installation
6. https://askubuntu.com/questions/1436576/2nd-monitor-not-detected
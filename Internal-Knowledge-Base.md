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
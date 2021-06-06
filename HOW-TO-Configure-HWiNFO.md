## HOW TO: Configure HWiNFO
Using HWiNFO with Rainmeter skins requires installing and configuring HWiNFO. No plug-ins are required. Initial HWiNFO configuration is much more complex than CoreTemp or SpeedFan.

### Some Things to Keep in Mind
+ AMD hardware is different in several important ways from Intel hardware. You will need to pay particular attention to how AMD CPU temperatures are reported.
+ Your PC may not have all the sensors needed for the Alien skin, or the sensors may have different names that those in this guide. Hardware from different manufactures will appear differently in HWiNFO; which is why HWiNFO is continually being updated as new hardware comes out.

### Install HWiNFO
Alien requires HWiNFO 7.02 or later. Please note that you **do not** need the HWiNFO Pro edition; the free edition will work fine.
>:thumbsup: The HWiNFO author has worked closely with the Rainmeter community and has been very supportive of keeping HWiNFO free for Rainmeter users. I encourage everyone who can afford it to make at least a one-time purchase of the program to show your appreciation for the author's efforts.

1. Download HWiNFO [here](https://www.hwinfo.com/download/).
2. Install the application and run it.

### Configure HWiNFO Settings
Once HWiNFO is installed, the next step is to configure the HWiNFO settings.

1. When launching HWiNFO the first time, the Welcome splash screen will appear.<br>![HWiNFO Welcome](https://github.com/SilverAzide/Gadgets/wiki/Images/HWiNFO-Welcome.png)
2. For the best user experience, check the **Sensors-only** option.
3. Click the **Settings** button to open the Settings window.<br>![HWiNFO Settings](https://github.com/SilverAzide/Gadgets/wiki/Images/HWiNFO-Settings.png)
4. Unlike previous versions of HWiNFO, you **do not** need to enable the **Shared Memory Support** option. You do need to enable this option if you use other Rainmeter skins that require it.
5. If you would like HWiNFO to start automatically when you log into Windows, check the **Auto Start** option.
6. If your computer has multiple GPUs, you may need to check one or both of the **Wake disabled GPUs** options and the **Poll Sleeping GPUs** options if HWiNFO cannot find your GPU when it is inactive.
7. Click **OK** to save your changes.
8. From the Welcome screen click **Run** to run HWiNFO.

### Configure Sensor Settings
After configuring the HWiNFO settings, the next step is to configure the Sensor settings.

1. Right-click the HWiNFO tray icon and select the **Sensors** option.<br>![HWiNFO Menu](https://github.com/SilverAzide/Gadgets/wiki/Images/HWiNFO-Menu.png)
2. At the bottom of the Sensor Status screen, click the **Configure Sensors** button ![Configure Sensors](https://github.com/SilverAzide/Gadgets/wiki/Images/HWiNFO-Sensor-Settings-Button.png).
3. On the **General** tab, in the **Polling Period** section, change the **Global** option to `1000` milliseconds and click the **Set** button.<br>![HWiNFO Sensor Settings General Tab](https://github.com/SilverAzide/Gadgets/wiki/Images/HWiNFO-Sensor-Settings.png)
4. If you want temperatures in Fahrenheit, change the **Temperature Units** setting to **Fahrenheit**.
5. Check the **Show all fans (including stopped or not present)** option. Normally, HWiNFO will only show fans that are running (or have run since the program was started). This can make configuration of your skin difficult, especially for laptops where the fans do not run all the time.
6. Select the **HWiNFO Gadget** tab.<br>![HWiNFO Sensor Settings Gadget Tab](https://github.com/SilverAzide/Gadgets/wiki/Images/HWiNFO-Sensor-Settings-Gadget.png)
7. Check the **Enable reporting to Gadget** option.
   >**NOTE:** To be clear, this tab and this option are in reference to the [HWiNFO Windows Sidebar Gadget](https://www.hwinfo.com/add-ons/), not the Rainmeter-based [Gadgets](https://github.com/SilverAzide/Gadgets#readme). Rainmeter skins can take advantage of HWiNFO's Sidebar Gadget configuration to allow using HWiNFO without the need to use the "Shared Memory Support" feature, and thus not require using the HWiNFO Pro edition of the application.
8. An "Entry" can be selected for monitoring by selecting the item in the list and checking the **Report value in Gadget** option. (Control-click or shift-click to select multiple entries.)
   Select the following entries (the actual names may differ depending on your hardware):
   + The `Core Max` (maximum of all cores) temperature entry for Intel CPUs, or the `CPU(Tdie)` or `CPU (Tctl/Tdie)` entry for AMD CPUs, if available;
   + The `CPU` fan RPM entry on the motherboard sensor;
   >**NOTE:** If you use other skins that use HWiNFO, enable every sensor entry needed by all skins you use. It is not recommended to enable every entry in the list for reporting, as this will noticeably impact your system performance.
9. As entries are selected for reporting, you may notice they are assigned an **Index** number. This index is the key to mapping your Gadget configuration to the sensor entries in HWiNFO. It is important to note that if you later add or remove entries for reporting, the index values may change and the list of indexes may be reordered. If this occurs, all your Rainmeter skins will need to be reconfigured to reference the proper indexes.
10. Click **OK** on the Sensor Settings dialog.
11. On the Sensors dialog, click the **Close and Save Changes** button ![Close Button](https://github.com/SilverAzide/Gadgets/wiki/Images/HWiNFO-Sensor-Settings-Close.png) to minimize the window.

### OK, What's Next?
The configuration of HWiNFO is complete at this point. The final step is to configure the Alien skin to work with your HWiNFO settings.

1. From the main Alien page, click the settings icon at the bottom of the skin.<br>![Settings](https://github.com/SilverAzide/Alien/wiki/Images/AlienSettings.png)
2. In the `HWiNFO Indexes` section, click the `LIST` button to view the sensor indexes as selected above.
3. Enter the index of the CPU temperature and CPU fan speed into the textboxes. You must press the `Enter` key to save your entries (this is a Rainmeter requirement).
4. Click the `SAVE CHANGES` button to save your changes and refresh the skin.

---
Tips on using HWiNFO with Rainmeter can be found [here](https://docs.rainmeter.net/tips/hwinfo/).<br>
For more information on HWiNFO, see the [HWiNFO](https://www.hwinfo.com/) website.

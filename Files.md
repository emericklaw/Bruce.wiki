## SD
Create Folders or Rename, Copy (to LittleFS also) and Delete files.

## LittleFS
Delete, Copy, Rename or Read files from LittleFS.

## WebUI
Make you device as an AP or connect to a network to use the WebUI, with this you can manage your files on the SD card and also LittleFS
Before setting up, you need to access http://bruce.local with the credentials on screen to have access to the manager.

### Customizing the WebUI
You can customize the WebUI by modifying the files in the [embedded_resources/web_interface](https://github.com/pr3y/Bruce/tree/main/embedded_resources/web_interface) folder.

After making your changes, upload the modified files to your device’s SD card or LittleFS inside a folder named `BruceWebUI`.

* You only need to upload the files you have modified.
* Any files not present in the BruceWebUI folder will automatically use the default version.

⚠️ **Note:** If you customize these files, you will need to keep your changes up to date with any future updates to the default WebUI.

## Mass Storage
You can now emulate a USB storage device and access the files of SD Card or LittleFS via USB.

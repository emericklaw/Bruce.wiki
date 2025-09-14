## SD
Create Folders or Rename, Copy (to LittleFS also) and Delete files.

## LittleFS
Delete, Copy, Rename or Read files from LittleFS.

## WebUI
Make you device as an AP or connect to a network to use the WebUI, with this you can manage your files on the SD card and also LittleFS
Before setting up, you need to access http://bruce.local with the credentials on screen to have access to the manager.

### Customizing the WebUI
The WebUI can be customized by editing the files found in the [embedded_resources/web_interface](https://github.com/pr3y/Bruce/tree/main/embedded_resources/web_interface) folder. Then upload to the SD Card or LittleFS into a folder called `BruceWebUI`.

You only need to upload the files you have modified, if a files is not present on the SD Card/LittleFS then the default version will be used.

## Mass Storage
You can now emulate a USB storage device and access the files of SD Card or LittleFS via USB.

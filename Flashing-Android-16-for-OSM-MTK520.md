# Flashing Android 16 for OSM-MTK520

## 1. Host Preparation & SP Flash Tool Setup
* Follow instructions on the MediaTek website to prepare the Host PC (Linux) for the flashing process (setting up udev USB device rules):
  https://genio.mediatek.com/doc/iot-yocto/latest/sw/yocto/get-started/env-setup/flash-env-linux.html#usb-device-rules

* Download `SP_Flash_Tool_Selector_exe_Linux_v1.2444.00.100.tar.xz` from ADLINK.
* Extract the archive and launch **SPFlashToolV6**:
  ```shell
  $ tar -xJvf SP_Flash_Tool_Selector_exe_Linux_v1.2444.00.100.tar.xz
  $ cd SP_Flash_Tool_Selector_exe_Linux_v1.2444.00.100/SP_Flash_Tool_V6
  $ ./SPFlashToolV6
  ```

## 2. Flashing Android Image
1. Extract the release package and copy the display-specific `lk.img` and `dtbo.img` binaries for your target display interface (`DP`, `DSI`, or `LVDS`) into the extracted image directory:
   ```shell
   $ unzip adlink-osm-mtk520-android-baklava_V1_R1_261105.zip
   $ cd adlink-osm-mtk520-android-baklava_V1_R1_261105
   $ cp image/<feature>/* .
   ```
   Replace `<feature>` with `DP`, `DSI`, or `LVDS` as required (for example, `cp image/DP/* .`).

2. Click **"choose"** and pick the `flash.xml` file from:
   `<extracted_android_image>/download_agent/flash.xml`
3. Select **"Format All + Download"** in the flashing option dropdown.
4. Check **"Auto Reboot"** to allow the board to automatically boot the flashed image after completion.
5. Click **"Download"** to start the flashing process.

![Image Selection and Flashing](Flashing-Android-16-for-OSM-MTK520.assets/image-selection-and-flashing.png)

6. Now power on the board with the Micro USB port connected to the Host PC using a compatible cable.
   The tool should detect the board and start downloading the images to the board.

![Flashing in progress](Flashing-Android-16-for-OSM-MTK520.assets/flashing-in-progress.png)

7. Wait for the flashing process to complete.

![Flashing Complete](Flashing-Android-16-for-OSM-MTK520.assets/flashing-complete.png)

The board will automatically reboot and boot the downloaded Android image.

Update [this YAML
file](https://github.com/DontCamp/dcs/blob/master/configs/skins.yml) with the
following:

* `name`: The name of the skin from the DCS files site
* `link`: The page on the DCS files site where the skin can be found
* `dl_url`: Direct link to download the skin file.  To find this direct link,
   press **F12** in your web browser to bring up the development tools, then
   switch to the **Network** tab, then press the **DOWNLOAD** button on the page.
   As the file downloads, the **Network** tab will reveal the direct download
   **Request URL**.
* `type`: The name DCS gives to the subdirectory where skins for this
   particular aircraft live.  Known aircraft types:
   
   ```
   A-10C
   AJS37
   AV8BNA
   f-14b
   F-5E-3
   FA-18C_hornet
   ka-50
   M-2000C
   MiG-21Bis
   uh-1h
   ```
   
* `sub_dir`: The subdirectory inside the skin archive provided by the skin
   author. This setting merely exists to prevent re-installation of skins you
   already have.  If a skin archive contains multiple subdirectories (skins), then
   listing just one of the subdirectories will be sufficient.
* `cache_archive`: Optional - set to `false` to disable installing skins from
   locally cached archive files.  Useful for skins under active development that
   require continual updates.
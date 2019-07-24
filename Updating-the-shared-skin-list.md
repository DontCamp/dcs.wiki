### Update [this YAML file](https://github.com/DontCamp/dcs/blob/master/configs/skins.yml) with the following:

* `name`: The name of the skin from the DCS files site
* `link`: The page on the DCS files site where the skin can be found.  Direct download URLs from other sites are supported as well.  
* `sub_dir`: The subdirectory inside the skin archive provided by the skin
   author. This setting merely exists to prevent re-installation of skins you
   already have.  If a skin archive contains multiple subdirectories (skins), then
   listing just one of the subdirectories will be sufficient.

### Special settings for skin developers:

* `cache_archive`: Set to `false` to disable installing skins from
   locally cached archive files.  Useful for skins under active development that
   require continual updates.
* `type`: This is the name DCS gives to the subdirectory where skins for this particular aircraft live.
  
   Known aircraft types:
   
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
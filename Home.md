# Summary
- [Usage](#Usage)
- [Config](#Config)
- [User info setup](#User-info-setup)
# Usage
Load module by running `$ gtklock -m /path/to/userinfo-module.so` or adding `modules=/path/to/userinfo-module.so` to your gtklock config.
If you installed both gtklock and the module using your package manager your can use `$ gtklock -m userinfo-module` and it will load from the system directory. gtklock should show your username above the clock. Proceed to [setup](#User-info-setup).
# Config
gtklock-userinfo-module has a few config options available in ~/.config/gtklock/config.ini:
```ini
[userinfo]
round-image=true
horizontal-layout=false
under-clock=false
```
# User info setup
There are a few tools to set your user info.
I recommend [mugshot](https://github.com/bluesabre/mugshot) and [SwaySettings](https://github.com/ErikReider/SwaySettings).
If you want to avoid using any tools, manually create a 96x96 PNG image at ~/.face.
# Automatically change sound device
Automatically switch to audio devices when connected.

## References
* [System](https://askubuntu.com/a/158250)
* [User](https://askubuntu.com/a/830848)

## Configuration
Create `~/.config/pulse/default.pa` and add:
```
.include /etc/pulse/default.pa
load-module module-switch-on-connect
```
## Restart pulseaudio
```
pulseaudio --kill
pulseaudio --start
```
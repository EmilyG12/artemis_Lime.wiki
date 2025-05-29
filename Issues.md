
# HTTP

HTTPS is required by the dashboard, however, cannot be used on the base node due to the inability to use the config option CONFIG_NET_SOCKETS_SOCKOPT_TLS.

# Touch screen

Touch screen using zephyr’s LVGL drivers for the touch screen appears to be entirely incompatible with the Bluetooth zephyr drivers. Upon touching the screen, the device will ultimately freeze.

# LVGL

The LVGL library as a whole, due to its constant need to run its timer handle, demands that all separate threading mechanisms be sequentially managed and handled on the lv_timer_handle’s wait time.






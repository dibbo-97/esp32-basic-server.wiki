https://github.com/kushWithoutWax/esp32-basic-server/issues/6

Soln-https://esp32.com/viewtopic.php?t=38903
Check 2 and 12. Both should be low. You can try removing everything connected to these pins externally to allow the internal pulldowns to do this automatically

Pin 12 cannot be connected while flashing
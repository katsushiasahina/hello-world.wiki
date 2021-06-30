# IP Power IP9258 DC supply repair
## Preface
 IP Power IP9258 is known to have weak internal 5V supply.

There are several workarounds to repair DC power supply by replacing
capacitors in the module. 

[Wiki : Power Switch IP9258](https://azug.minpet.unibas.ch/wikiobsvermes/index.php/Power_Switch_IP9258)

[Youtube : IP Power 9258 fail....](https://www.youtube.com/watch?v=6p-Syj4tCB4)

## Repair
Original DC power supply is very small, and it uses glue to fix parts.
I had replaced capacitor (450V 10uF) once, but problem still arises.

## Commercially available parts
Recently thare are many 5V DC spplies in the market. I tried to
investigate USB charger can replace the original DC supply.

[Ken Shirriff's Blog](http://www.righto.com/2012/10/a-dozen-usb-chargers-in-lab-apple-is.html)

http://www.righto.com/2012/10/a-dozen-usb-chargers-in-lab-apple-is.html

https://lygte-info.dk/info/usbPowerSupplyTest%20UK.html

http://www.righto.com/2012/05/apple-iphone-charger-teardown-quality.html

I bought several USB charger and disassembled but they are very tightly
packed. And their AC-in plug/USB DC-out location is not good.

Finally I fonud Apple iPhone 5W (5V 1A) charger can be built into the
chassis without disassembling the plastic body of USB charger.
This is really great for isolating the mains and internal circuits by
thick plastic body.

Remaining issues are how to wire mains to the USB charger and how to connect
USB 5V to pc board of IP9258.

Here are several photos which explains how to fit Apple USB carger to
IP9258 chasis.


Welcome to the hello-world wiki!

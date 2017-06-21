You can see exactly what the clients (screens) show by going to http://client.osmo.icserver.caux.iofc.org. Server Sent Events are used to push information about the image to display to the clients, which is not supported in some non-modern browsers. To see it, you should use a modern browser (the latest stable versions of Chrome or Firefox should work).

Client setup for kiosk mode:

* Debian 9 (stretch)
* install nodm
* use an .xinitrc script like this one (must be executable!):

<pre>
while ! wget -q client.osmo.caux.iofc.org; do
    sleep 5
done

# Hide mouse cursor
unclutter &

chromium --kiosk --incognito http://client.osmo.caux.iofc.org &

xset -dpms
xset s off
exec dwm
</pre>

and tell nodm to use that as the X session script (dpkg-reconfigure nodm).
## No images appear/an image is stuck on screen

### Does the client have a working network connection?

If a client has a transient network problem, it should reconnect, but it's possible the client has just totally lost network access altogether. Try pinging it, whatever.

### Is the populator running?

    icserver$ redis-cli subscribe osmo
    Reading messages... (press Ctrl-C to quit)
    1) "subscribe"
    2) "osmo"
    3) (integer) 1
    1) "message"
    2) "osmo"
    3) "__empty__"
    1) "message"
    2) "osmo"
    3) "__empty__"
    ^C

If you just see "__empty__", there's nothing in the queue.

If you don't see anything at all after the subscription acknowledgement, the publisher isn't running (start it with `service osmo-publisher start`).

### Is the client app running?

If an image gets stuck and never disappears, or you can't connect at all, maybe the client app isn't running for some reason. You should see something like this:

    icserver$ curl -sH 'Host: client.osmo.icserver.caux.iofc.org' localhost/stream
    data: 1

    data: IofC_Swiss_5.png
    ^C

If you don't see anything, check the configs, and if they look okay, try restarting apache2.

### Failing that

If you got here and it's still not working, you have probably found a bug and should contact me.

## Admin interface gives 500 on image upload

The permissions on your media dir are probably wrong. They need to be accessible to the user that your web server is running as (or your WSGI server).

## Debugging 500 errors

Because flask is, uhm, 'limited', to put it charitably, you need to start up the part of osmo (admin or client) in debug mode to see what is failing.

For the admin

    . /srv/osmo/venv/bin/activate
    cd /srv/osmo/code/osmo
    CONFIG_FILE=/srv/osmo/local_config/dev.json python admin.py

For the client

    . /srv/osmo/venv/bin/activate
    cd /srv/osmo/code/osmo
    CONFIG_FILE=/srv/osmo/local_config/dev.json python client.py

Then go to http://127.0.0.1:port (check your dev.json) and go to the page that is failing, and flask will be kind enough to show you where it blows up, exactly. Why it can't log the backtrace in a log file while running in production mode is completely beyond me.
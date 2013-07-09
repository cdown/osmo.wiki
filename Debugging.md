## No images appear/an image is stuck on screen

### Is the populator running?

    icserver$ redis-cli subscribe osmo
    Reading messages... (press Ctrl-C to quit)
    1) "subscribe"
    2) "osmo"
    3) (integer) 1
    1) "message"
    2) "osmo"
    3) "Grampari_4.png"
    1) "message"
    2) "osmo"
    3) "TV_Slides_P5.png"
    ^C

If you don't see anything, there are two possibilities:

- the publisher isn't running (start it with `service osmo-publisher start`), or
- you have no items to display right now.

### Does the client have a working network connection?

If a client has a transient network problem, it should reconnect, but it's possible the client has just totally lost network access altogether. Try pinging it, whatever.

### Are there items that should be active?

If the latter is true, you won't see anything marked "active" in the admin interface. Or, you can do something like this:

    icserver$ cd /srv/osmo/code
    icserver$ . ../venv/bin/activate
    icserver$ python -c 'from osmo.db import Database;print(Database().get_state())'
    [(u'IofC_Swiss_5.png', 15.0), (u'Tuesday_Workshops_En.png', 20.0)]
    
If you get back `[]`, there's nothing active.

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
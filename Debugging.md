## No items appear on screen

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

### Are there items that should be active?

If the latter is true, you won't see anything marked "active" in the admin interface. Or, you can do something like this:

    icserver$ cd /srv/osmo/code
    icserver$ . ../venv/bin/activate
    icserver$ python -c 'from osmo.db import Database;print(Database().get_state())'
    [(u'IofC_Swiss_5.png', 15.0), (u'Tuesday_Workshops_En.png', 20.0)]
    
If you get back `[]`, there's nothing active.
# System requirements

`apt-get install redis-server libapache2-mod-wsgi python-setuptools python-virtualenv build-essential`

# virtualenv

Make a virtualenv for osmo:

    cd /srv/osmo
    virtualenv --no-site-packages venv
    . venv/bin/activate
    pip install redis
    pip install flask

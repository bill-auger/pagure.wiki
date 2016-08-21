### PAGURE SETUP

this recipe should be sufficient to setup a new fedora24 server or migrate existing data to a new machine
* all persistent data is stored out of tree to ease upgrades and re-installs


## set some convenience vars
```
* NOTE: apt will create a default user named gitolite3 with home at /var/lib/gitolite3
        dpkg-reconfigure to create or use existing user with any name (e.g. git) with any home (e.g. /srv/git/)
        user home must match $GITOLITE_HOME_DIR above
$ sudo su
# GITOLITE_USER='the-gitolite-user' # (e.g. 'git' or 'gitolite3')
# GITOLITE_HOME_DIR=/path/to/gitolite/user/home/on/large/disk # (e.g. '/srv/git')
```

## prepare the system
```
# dnf install pagure
# mv /etc/pagure/pagure.cfg /etc/pagure/pagure.cfg.orig
# rmdir /var/lib/$GITOLITE_USER
# mkdir -p $GITOLITE_HOME_DIR/repositories/{docs,forks,tickets,requests,remotes}
# mkdir -p $GITOLITE_HOME_DIR/{releases,keydir}
# touch    $GITOLITE_HOME_DIR/gitolite.conf
# ln -s    $GITOLITE_HOME_DIR/releases /var/www/releases
# ln -s    $GITOLITE_HOME_DIR /var/lib/$GITOLITE_USER
# ln -s    $GITOLITE_HOME_DIR/pagure.cfg /etc/pagure/pagure.cfg
# chown -R $GITOLITE_USER:$GITOLITE_USER $GITOLITE_HOME_DIR
# setfacl -Rdm user:apache:rx $GITOLITE_HOME_DIR
```

<!-- this section may be removed
## configure pagure
* NOTE: on initial install you will need a .gitolite.rc - there are examples under files/ for gitolite v2 and v3
        be sure that UMASK is set to 0027 (rwxr.x...) so that git-daemon (in the git group) has read access
```
* NOTE: on initial install you will need notabug_config.py or customize /etc/pagure/pagure.cfg
* NOTE: keys 'WSGIDaemonProcess pagure/ and 'WSGIDaemonProcess paguredocs' in /etc/httpd/conf.d/pagure.conf
        must refer to the correct $GITOLITE_USER
$ echo "APP_DOMAIN = 'notabug.org'"               >  $PAGURE_DATA_DIR/pagure.cfg
$ echo "PAGURE_DATA_DIR = '$PAGURE_DATA_DIR'"     >> $PAGURE_DATA_DIR/pagure.cfg
$ echo "GITOLITE_HOME_DIR = '$GITOLITE_HOME_DIR'" >> $PAGURE_DATA_DIR/pagure.cfg
$ cat $PAGURE_DATA_DIR/notabug_config.py          >> $PAGURE_DATA_DIR/pagure.cfg
$ nano $PAGURE_DATA_DIR/default_config.orig.py # tweak for current environment
$ mv pagure/default_config.py pagure/default_config.orig.py
$ ln -s $PAGURE_DATA_DIR/default_config.py pagure/default_config.py
```
-->

## prepare the database
```
# PAGURE_CONFIG=/etc/pagure/pagure.cfg python /usr/share/pagure/pagure_createdb.py
```





###CONFIG TODO:
```
# real db            - multiple keys
# gitolite config    - multiple keys
# eventsource        - multiple keys
# webhooks and redis - multiple keys
# email              - multiple keys
SHOW_PROJECTS_INDEX = ['repos', 'myrepos', 'myforks']
GIT_URL_SSH = 'ssh://git@' + APP_DOMAIN + '/'
GIT_URL_GIT = 'git://' + APP_DOMAIN + '/'
ADMIN_GROUP = 'sysadmin-main' # None ???
SSH_KEYS = {'RSA': {'fingerprint': '<foo>', 'pubkey': '<bar>'}}
SESSION_COOKIE_SECURE = False # should always be set to True in production
```

FEATURES TODO:
```
# BLACKLISTED_PROJECTS , ALLOWED_PREFIX , BLACKLISTED_GROUPS would be relevant for re-routing repos urls
```


### PAGURE SETUP

## install system dependencies
```
$ sudo apt install libffi-dev libjpeg-dev libgit2-dev virtualenv libpython2.7-dev gitolite3
$ git clone https://pagure.io/pagure.git
```

## chroot into python environment
```
$ cd pagure
$ virtualenv pagure_env
$ source ./pagure_env/bin/activate
```

## install python dependencies
```
$ pip install pygit2==0.24.* # installed version of libgit2
$ pip install -r requirements.txt
```

## prepare the database
```
$ PAGURE_DATA_DIR=/path/to/large/disk
$ GITOLITE_HOME_DIR=/path/to/gitolite/user/home
$ mkdir $PAGURE_DATA_DIR/{repos,docs,forks,tickets,requests}
$ python createdb.py
```

## configure gitolite
```
* NOTE: apt will create a default user named gitolite3 with home at /var/lib/gitolite3
        dpkg-reconfigure to create or use existing user with any name (e.g. git) with any home (e.g. /home/git/)
        user home must match $GITOLITE_HOME_DIR above
$ suc dpkg-reconfigure gitolite3
$ su -c 'mv    $GITOLITE_HOME_DIR/.gitolite/keydir/            $PAGURE_DATA_DIR/keydir/'                        git
$ su -c 'mv    $GITOLITE_HOME_DIR/.gitolite/conf/gitolite.conf $PAGURE_DATA_DIR/gitolite.conf'                  git
$ su -c 'mv    $GITOLITE_HOME_DIR/repositories/                $PAGURE_DATA_DIR/repos/'                         git
$ su -c 'ln -s $PAGURE_DATA_DIR/gitolite.conf                  $GITOLITE_HOME_DIR/.gitolite/conf/gitolite.conf' git
$ su -c 'ln -s $PAGURE_DATA_DIR/keydir                         $GITOLITE_HOME_DIR/.gitolite/keydir'             git
$ su -c 'ln -s $PAGURE_DATA_DIR/repos                          $GITOLITE_HOME_DIR/repositories'                 git
```

## configure pagure
```
$ echo "APP_DOMAIN = 'notabug.org'"               >  pagure/notabug_config.py
$ echo "PAGURE_DATA_DIR = '$PAGURE_DATA_DIR'"     >> pagure/notabug_config.py
$ echo "GITOLITE_HOME_DIR = '$GITOLITE_HOME_DIR'" >> pagure/notabug_config.py
$ cat $PAGURE_DATA_DIR/notabug_config.py          >> pagure/notabug_config.py
$ nano pagure/notabug_config.py # tweak
$ cp pagure/default_config.py pagure/default_config.orig.py
$ ln -s `pwd`/pagure/notabug_config.py `pwd`/pagure/default_config.py
```

## launch the application at http://127.0.0.1:5000
```
$ ./runserver.py
```
## To get some profiling information you can also run it as:
```
$ ./runserver.py --profile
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


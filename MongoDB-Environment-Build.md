This page shows how to build the MongoDB environment for the running of GoWeb project.

## 1. Install MongoDB

```
[1].download mongodb (http://www.mongodb.org/downloads)
    $ curl -O https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-3.2.6.tgz
[2].unzip and copy it to "/usr/local/"：
    $ sudo cp -r /home/<username>/Desktop/mongodb3.2.6 /usr/local/
[3].Make Path Config: (".bashrc" for linux and ".bashrc_profile" for mac)
    $ vim ~/.bashrc
    add "export PATH=$PATH:/usr/local/mongodb3.2.6/bin" to end of file ".bashrc"
    save and exit, then run "$ source ~/.bashrc"
[4].review result
    “$ echo ${PATH} ” or “$ mongo”
```

## 2.make db and log setting
```
    create dir db：$ mkdir -p /usr/local/mongodb3.2.6/data/db
    create dir log：$ mkdir /usr/local/mongodb3.2.6/log
    create file mongodb.log：$ touch /usr/local/mongodb3.2.6/log/mongodb.log
```
## 3.make mongodb start config
    $ touch /usr/local/mongodb3.2.6/mongodb.conf
```
set content of mongodb.conf as:
    port=10001
    dbpath=/usr/local/mongodb3.2.6/data/db  # absolute path
    logpath=/usr/local/mongodb3.2.6/log/mongodb.log  # absolute path
    fork = true
    oplogSize=2048 #similar to mysql’s log scroll，unit is MB
```
## 4.run mongodb
    $mongod -f /usr/local/mongodb3.2.6/mongodb.conf

## 5.create db and user
```
  link mongodb : $ mongo 127.0.0.1:10001
  create db : > use goweb_test
  create user : > db.createUser({"user":"goweb_test", "pwd":"goweb_test", roles:[]})
```

### mongodb environment build finish, run test cases in GoWeb (dir "src/tests").
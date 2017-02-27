# PROCFILE

We use procfile to start multiple instances of the server and/or other processes. An example of starting both the web and mongodb is shown below:

```bash
web: npm start
mongo: mongod --config /usr/local/etc/mongod.conf
```

Alternatively, we can also use `PM2`.
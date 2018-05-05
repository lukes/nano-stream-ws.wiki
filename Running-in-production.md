### Daemonizing the processes

You can daemonize the executables however you like on your server. One very handy and node-friendly method is to use [`pm2`](http://pm2.keymetrics.io/docs/usage/quick-start/).

    npm install pm2@latest -g

Then tell pm2 to manage the two executables:

    pm2 start nano-stream-x
    pm2 start nano-stream-ws
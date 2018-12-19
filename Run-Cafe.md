If you are using `textile` to develop and application, you may want to run the daemon in `cafe mode`. This means the node will be open for your app to relay messages to other users when they are offline, cache larger files (e.g. encrypted images) for the network, and help with the p2p discovery in general.

To run your node in cafe mode you need to edit the config found in `.textile/repo/textile`.

If you installed a release of textile-go, this will be in your HOME directory.

You'll need to edit the `Cafe` entry. It should look like,

```
    "Cafe": {
        "Host": {
            "Open": false
        },
        "Client": {
            "Mobile": {
                "P2PWireLimit": 20000
            }
        }
    }
```

You'll just change the field `"Open": false` to `"Open": true`, like this,

```
    "Cafe": {
        "Host": {
            "Open": true
        },
        "Client": {
            "Mobile": {
                "P2PWireLimit": 20000
            }
        }
    }
```

Restart your daemon and you are off to the races!
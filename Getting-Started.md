Before you jump into using and playing with Textile, you'll need to have a working Textile binary. If you're interested in developing with Textile, you can [[follow these steps]|Development-Setup] to get your development environment setup, otherwise, you can download the latest [binary release](https://github.com/textileio/textile-go/releases):

```
wget https://github.com/textileio/textile-go/releases/download/{release}/textile-go_{release}_{os}-amd64.tar.gz
tar xvfz textile-go_{release}_{os}-amd64.tar.gz
rm textile-go__{release}_{os}-amd64.tar.gz
sudo ./install.sh
```

Where `{release}` and `{os}` are the release (e.g., `v1.0.0`) and operating system (e.g., `linux`) that you are using. This should install the binary in your `PATH`, so that it is available from the command-line as `textile`.

# Initial Setup

We only really need to do this once, but what we're doing is creating a new Textile _Wallet_, initializing a new _Peer_ with the default Wallet account, and then firing up the Textile _`daemon`_ which will allow us to query and interact with our Peer. You can read more about what exactly these steps are doing throughout this wiki, but for the purposes of this 'getting started' guide, just think of these as one-time initialization steps.

```
textile wallet init
```

Copy the output to a safe/secure place (we recommend something like [1Password](https://1password.com/) or your OS's keychain/keyring system). You’ll need `SECRET SEED` to initialize a new wallet ID:

```
textile init --seed=blahblahblah
```

This will create a new peer/repo in `~/.textile` by default (you can specify a custom location with the `--repo-dir=` flag). We can take a look at the config file (`~/.textile/repo/textile`) for that peer, and edit it if we need to (e.g., change ports etc), though for the purposes of this guide we can leave everything as their defaults.

If you want to tail the logs during development so you can see what's going on, open up a new terminal, and do:

```
tail -f ~/.textile/repo/logs/textile.log
```

Now, we just fire up the `daemon` and you're ready to go:

```
textile daemon
```

If you ever get 'stuck' along the way, or want to learn more about a command or tool that Textile provides you can always call `textile --help`, and any of the textile sub-commands also have their own help entry. For example, to learn more about the `init` command, try `textile init --help`.
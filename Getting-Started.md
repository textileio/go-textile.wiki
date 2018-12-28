Before you jump into using and playing with Textile, you'll need to have a working Textile Go development environment going. This is easier than ever to get setup, and just requires a few developer tools and some initial build steps. If you already have a development environment setup (or are using a [pre-compiled binary](https://github.com/textileio/textile-go/releases)), you can probably just skip to the [[Quick-Start]] guide, or even to more advanced topics like running in [[Cafe Mode|Run-Cafe]].

First, you'll need [Go installed](https://golang.org/doc/install). Some of our developer tools assume you have a pretty recent version (we're currently on `go1.11`), so just be aware. While you're at it, make sure your Go environment variables are setup (they should be by default). You might need to set `GOROOT` and `GOPATH` and update your `PATH` to reflect where your go binary is installed. Here are [some good instructions](https://blog.learngoprogramming.com/what-are-goroot-and-gopath-1231b084723f) on getting this all setup.

# Developer tools

We'll be using [`dep` for Golang dependency management](https://github.com/golang/dep), and [`git` for fetching packages](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git). You’ll also need [`gx` for `ipfs`/`libp2p` dependencies](https://github.com/whyrusleeping/gx). Installation instructions for these various tools will depend on your OS, but both have good instructions. For example, on Mac they're both just a simple `brew install` away. For `gx`, you’ll just do:

```
go get -u github.com/whyrusleeping/gx
go get -u github.com/whyrusleeping/gx-go
```

# Installing `textile-go`

This part is easy! Just grab the package from our [GitHub repo](https://github.com/textileio/textile-go) and get installing:

```
go get github.com/textileio/textile-go
cd ~/go/src/github.com/textileio/textile-go/
make setup
```

While you're at it, you might as well build and install the command line tools:

```
make build && make install
```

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
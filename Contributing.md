If you are interested in developing with Textile, you'll need to setup a Go development environment. This is easier than ever to get going, and just requires a few developer tools and some initial build steps. If you already have a development environment setup (or are using a [pre-compiled binary](https://github.com/textileio/go-textile/releases)), you can probably just skip to the [[Quick-Start]] guide, or even to more advanced topics like [[Cafes|Cafes]].

First, you'll need [Go installed](https://golang.org/doc/install). Some of our developer tools assume you have a pretty recent version (we're currently on `go1.11`), so just be aware. While you're at it, make sure your Go environment variables are setup (they should be by default). You might need to set `GOROOT` and `GOPATH` and update your `PATH` to reflect where your go binary is installed. Here are [some good instructions](https://blog.learngoprogramming.com/what-are-goroot-and-gopath-1231b084723f) on getting this all setup.

## Contributing

#### Go get the source code

    $ go get github.com/textileio/go-textile

You can ignore the `gx` package errors. You'll need two package managers to get setup…

#### Install the golang package manager, `dep`

MacOS:

    $ brew install dep
    
Debian:

    $ sudo apt-get install go-dep

#### Install the IPFS package manager, `gx`

    $ go get -u github.com/whyrusleeping/gx
    $ go get -u github.com/whyrusleeping/gx-go

#### Install the dependencies managed by `dep` and `gx`

    $ cd $GOPATH/src/github.com/textileio/go-textile
    $ make setup

#### Run the tests

    $ make test

## Building

There are various things to build…

#### CLI/daemon

    $ make build

#### iOS Framework

    $ go get golang.org/x/mobile/cmd/gomobile
    $ gomobile init
    $ make ios

#### Android Framework

    $ go get golang.org/x/mobile/cmd/gomobile
    $ gomobile init
    $ make android

#### Docs

    $ make docs

#### Tray app

The build is made by a vendored version of `go-astilectron-bundler`. Due to Go's painful package management, you'll want to delete any `go-astilectron`-related binaries and source code you have installed from `github.com/asticode` in your `$GOPATH`. Then you can install the vendored `go-astilectron-bundler`:

```
go install ./vendor/github.com/asticode/go-astilectron-bundler/astilectron-bundler
```

Change into the `tray` folder and build the app:

```
cd tray
astilectron-bundler -v
```

Double-click the built app in `tray/output/{darwin,linux,windows}-amd64`, or run it directly:

```
go run *.go
```

You can also build the architecture-specific versions with:

```
astilectron-bundler -v -c bundler.{darwin,linux,windows}.json
```

##### Linux

On Linux, you also have to `apt-get install libappindicator1 xclip libgconf-2-4` due to an issue with building Electron-based apps.


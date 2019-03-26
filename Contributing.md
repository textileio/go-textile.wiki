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

#### Build and install

    $ make build && make install

Now you're ready to follow the rest of the [[Getting Started|Getting-Started]] guide, or more advanced topics!
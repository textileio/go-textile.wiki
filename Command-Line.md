Textile includes a comprehensive set of command-line tools for developing, modifying, and controlling server-/desktop-based Textile peers. The command-line interface provides tools for controlling the Textile config file, adding and modifying threads, adding/commenting on files, sending messages (chat), and much more! This wiki page provides a comprehensive summary of the various tools, but specific command-line examples are also provided throughout this wiki, which readers are encouraged to explore. Additionally, to get started, try `textile --help` or `textile commands` for a listing of textile command-line tools.

# `version`

**Usage:**
  
`textile [options] version`  
  
Print the current version and exit.  
  
Help Options:  
`-h`, `--help`      Show this help message  
  
  
# `wallet`

## `wallet init`

**Usage:**
  
`textile [options] wallet init `  
  
Initializes a new account wallet backed by a mnemonic recovery phrase.  
  
  
Help Options:  
`-h`, `--help`            Show this help message  
  
Command Options:  
`-w`, `--word-count=` Number of mnemonic recovery phrase words: 12,15,18,21,24.  
(default: 12)  
`-p`, `--password=`   Mnemonic recovery phrase password (omit if none).  
  
  
## `wallet accounts`

**Usage:**
  
`textile [options] wallet accounts `  
  
Shows the derived accounts (address/seed pairs) in a wallet.  
  
  
Help Options:  
`-h`, `--help`          Show this help message  
  
Command Options:  
`-p`, `--password=` Mnemonic recovery phrase password (omit if none).  
`-d`, `--depth=`    Number of accounts to show. (default: 1)  
`-o`, `--offset=`   Account depth to start from. (default: 0)  
  
  
# `init`

**Usage:**
  
`textile [options] init [init`-options`]`  
  
Initialize the node repository and exit.  
  
Help Options:  
`-h`, `--help`                   Show this help message  
  
Command Options:  
`-s`, `--seed=`              Account seed (run 'wallet' command to generate new seeds).  
`-p`, `--pin-code=`          Specify a pin code for datastore encryption.  
`-r`, `--repo-dir=`          Specify a custom repository path.  
  
Address Options:  
`-a`, `--api-bind``-addr=`     Set the local API address. (default: 127.0.0.1:40600)  
`-c`, `--cafe-bind``-addr=`    Set the cafe REST API address. (default: 127.0.0.1:40601)  
`-g`, `--gateway-bind``-addr=` Set the IPFS gateway address. (default: 127.0.0.1:5050)  
  
Cafe Options:  
`--public-ip=`         Required with `--cafe-open` on an image / server with a  
public IP address.  
`--cafe-open`          Opens the p2p Cafe Service for other peers.  
  
IPFS Options:  
`--server`             Apply IPFS server profile.  
`--swarm-ports=`       Set the swarm ports (TCP,WS). Random ports are chosen by  
default.  
  
Log Options:  
`-l`, `--log-level=`         Set the logging level [debug, info, notice, warning,  
error, critical]. (default: error)  
`-n`, `--no-log``-files`       Write logs to stdout instead of rolling files.  
  
  
# `migrate`

**Usage:**
  
`textile [options] migrate [migrate`-options`]`  
  
Migrate the node repository and exit.  
  
Help Options:  
`-h`, `--help`          Show this help message  
  
Command Options:  
`-r`, `--repo-dir=` Specify a custom repository path.  
`-p`, `--pin-code=` Specify the pin code for datastore encryption (omit of none was  
used during init).  
  
  
# `daemon`

**Usage:**
  
`textile [options] daemon [daemon`-options`]`  
  
Start a node daemon session.  
  
Help Options:  
`-h`, `--help`          Show this help message  
  
Command Options:  
`-p`, `--pin-code=` Specify the pin code for datastore encryption (omit of none was  
used during init).  
`-r`, `--repo-dir=` Specify a custom repository path.  
`-l`, `--logs=`     Control subcommand log level. e.g., `--logs=`"tex`-core`: debug" Can  
be used multiple times.  
  
  
# `commands`

**Usage:**
  
`textile [options] commands`  
  
List all available textile commands.  
  
Help Options:  
`-h`, `--help`      Show this help message  
  
  
# `address`

**Usage:**
  
`textile [options] address [address`-options`]`  
  
Shows the local node's wallet address.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `blocks`

## `blocks ls`

**Usage:**
  
`textile [options] blocks ls `  
  
Paginates blocks in a thread.  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-t`, `--thread=`      Thread ID. Omit for default.  
`-o`, `--offset=`      Offset ID to start listing from.  
`-l`, `--limit=`       List page size. (default: 5)  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `blocks get`

**Usage:**
  
`textile [options] blocks get `  
  
Gets a thread block by ID.  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `cafes`

## `cafes add`

**Usage:**
  
`textile [options] cafes add  `  
  
Registers with a cafe and saves an expiring service session token.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `cafes ls`

**Usage:**
  
`textile [options] cafes ls `  
  
List info about all active cafe sessions.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `cafes get`

**Usage:**
  
`textile [options] cafes get `  
  
Gets and displays info about a cafe session.  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `cafes rm`

**Usage:**
  
`textile [options] cafes rm deregisters a cafe (content will expire based on the cafe's service rules).`  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `cafes messages`

**Usage:**
  
`textile [options] cafes messages `  
  
Check for messages at all cafes. New messages are downloaded and processed opportunistically.  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `chat`

**Usage:**
  
`textile [options] chat [chat`-options`]`  
  
Starts an interactive chat session in a thread.  
Omit the `--thread` option to use the default thread (if selected).  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-t`, `--thread=`      Thread ID. Omit for all.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `comments`

## `comments add`

**Usage:**
  
`textile [options] comments add `  
  
Adds a comment to a thread block.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-b`, `--block=`       Thread block ID. Usually a file(s) block.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `comments ls`

**Usage:**
  
`textile [options] comments ls `  
  
Lists comments on a thread block.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-b`, `--block=`       Thread block ID. Usually a file(s) block.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `comments get`

**Usage:**
  
`textile [options] comments get `  
  
Gets a thread comment by block ID.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `comments ignore`

**Usage:**
  
`textile [options] comments ignore `  
  
Ignores a thread comment by its block ID.  
This adds an "ignore" thread block targeted at the comment.  
Ignored blocks are by default not returned when listing.   
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `config`

**Usage:**
  
`textile [options] config [config`-options`]`  
  
The config command controls configuration variables.  
It works much like 'git config'. The configuration  
values are stored in a config file inside your Textile  
repository.  
  
Getting config values will report the currently active  
config settings. This may differ from the values specifed  
when setting values.  
  
When changing values, valid JSON types must be used.  
For example, a string should be escaped or wrapped in  
single quotes (e.g., \"127.0.0.1:40600\") and arrays and  
objects work fine (e.g. '{"API": "127.0.0.1:40600"}')  
but should be wrapped in single quotes. Be sure to restart  
the daemon for changes to take effect.  
  
Examples:  
  
Get the value of the 'Addresses.API' key:  
  
$ textile config Addresses.API  
$ textile config Addresses/API # Alternative syntax  
  
Print the entire Textile config file to console:  
  
$ textile config  
  
Set the value of the 'Addresses.API' key:  
  
$ textile config Addresses.API \"127.0.0.1:40600\"  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `contacts`

## `contacts ls`

**Usage:**
  
`textile [options] contacts ls list known contacts.`  
  
Include the `--thread` flag to list contacts for a given thread.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-t`, `--thread=`      Thread ID. Omit for all known contacts.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `contacts get`

**Usage:**
  
`textile [options] contacts get get contact information.`  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `contacts add`

**Usage:**
  
`textile [options] contacts add add a new contact.`  
  
Use the `--username` flag to specify a username.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-n`, `--username=`    New contact's username. Omit to use peer id.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `add`

**Usage:**
  
`textile [options] add [add`-options`]`  
  
Adds a file or directory of files to a thread. Files not supported  
by the thread schema are ignored. Nested directories are included.  
Use the `--group` option to add directory files as a single object.  
Omit the `--thread` option to use the default thread (if selected).  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-t`, `--thread=`      Thread ID. Omit for default.  
`-c`, `--caption=`     File(s) caption.  
`-g`, `--group`        Group directory files.  
`-v`, `--verbose`      Prints files as they are processed.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `ls`

**Usage:**
  
`textile [options] ls [ls`-options`]`  
  
Paginates thread files.  
Omit the `--thread` option to paginate all files.  
Specify "default" to use the default thread (if selected).  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-t`, `--thread=`      Thread ID. Omit for all.  
`-o`, `--offset=`      Offset ID to start listing from.  
`-l`, `--limit=`       List page size. (default: 5)  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `get`

**Usage:**
  
`textile [options] get [get`-options`]`  
  
Gets a thread file by block ID.  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `ignore`

**Usage:**
  
`textile [options] ignore [ignore`-options`]`  
  
Ignores a thread file by its block ID.  
This adds an "ignore" thread block targeted at the file.  
Ignored blocks are by default not returned when listing.  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `keys`

**Usage:**
  
`textile [options] keys [keys`-options`]`  
  
Shows file keys under the given target from an add.  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `invites`

## `invites create`

**Usage:**
  
`textile [options] invites create `  
  
Creates a direct peer`-to-peer` or external invite to a thread.  
Omit the `--peer` option to create an external invite.  
Omit the `--thread` option to use the default thread (if selected).  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-t`, `--thread=`      Thread ID. Omit for default.  
`-p`, `--peer=`        Peer ID. Omit to create an external invite.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `invites ls`

**Usage:**
  
`textile [options] invites ls `  
  
Lists all pending thread invites.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `invites accept`

**Usage:**
  
`textile [options] invites accept `  
  
Accepts a direct peer`-to-peer` or external invite to a thread.  
Use the `--key` option with an external invite.  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-k`, `--key=`         Key for an external invite.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `invites ignore`

**Usage:**
  
`textile [options] invites ignore `  
  
Ignores a direct peer`-to-peer` invite to a thread.  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `swarm`

## `swarm connect`

**Usage:**
  
`textile [options] swarm connect `  
  
Opens a new direct connection to a peer address.  
  
The address format is an IPFS multiaddr:  
  
ipfs swarm connect /ip4/104.131.131.82/tcp/4001/ipfs/QmaCpDMGvV2BGHeYERUEnRQAwe3N8SzbUtfsmvsqQLuvuJ  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `swarm peers`

**Usage:**
  
`textile [options] swarm peers `  
  
Lists the set of peers this node is connected to.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-v`, `--verbose`      Display all extra information.  
`-s`, `--streams`      Also list information about open streams for each peer.  
`-l`, `--latency`      Also list information about latency to each peer.  
`-d`, `--direction`    Also list information about the direction of connection.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `cat`

**Usage:**
  
`textile [options] cat [cat`-options`]`  
  
Displays the data behind an IPFS CID (hash).  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-k`, `--key=`         Encyrption key.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `likes`

## `likes add`

**Usage:**
  
`textile [options] likes add `  
  
Adds a like to a thread block.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-b`, `--block=`       Thread block ID. Usually a file(s) block.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `likes ls`

**Usage:**
  
`textile [options] likes ls `  
  
Lists likes on a thread block.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-b`, `--block=`       Thread block ID. Usually a file(s) block.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `likes get`

**Usage:**
  
`textile [options] likes get `  
  
Gets a thread like by block ID.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `likes ignore`

**Usage:**
  
`textile [options] likes ignore `  
  
Ignores a thread like by its block ID.  
This adds an "ignore" thread block targeted at the like.  
Ignored blocks are by default not returned when listing.   
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `logs`

**Usage:**
  
`textile [options] logs [logs`-options`]`  
  
List or change the verbosity of one or all subsystems log output.  
  
Use the `--subsystem` option to control a given subsystem's log level. Omit to list/change  
all subsystems.  
Use the `--level` option to control the log level. One of: debug, info, warning, error,  
critical. Omit to get current level.  
Use the `--tex-only` flag to list/edit Textile subsystems only, otherwise, include all  
available subsystems.  
  
Textile logs piggyback on the IPFS event logs, so this command allows users to control  
specific subsystem logs for finer control.  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-s`, `--subsystem=`   The subsystem logging identifier. Omit for all.  
`-l`, `--level=`       The log level, with 'debug' the most verbose and 'critical' the  
least verbose.  
`-t`, `--tex-only`     Whether to list/change only Textile subsystems, or all  
available subsystems.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `messages`

## `messages add`

**Usage:**
  
`textile [options] messages add `  
  
Adds a message to a thread.  
Omit the `--thread` option to use the default thread (if selected).  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-t`, `--thread=`      Thread ID. Omit for default.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `messages ls`

**Usage:**
  
`textile [options] messages ls `  
  
Paginates thread messages.  
Omit the `--thread` option to paginate all messages.  
Specify "default" to use the default thread (if selected).  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-t`, `--thread=`      Thread ID. Omit for all.  
`-o`, `--offset=`      Offset ID to start listing from.  
`-l`, `--limit=`       List page size. (default: 10)  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `messages get`

**Usage:**
  
`textile [options] messages get `  
  
Gets a thread message by block ID.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `messages ignore`

**Usage:**
  
`textile [options] messages ignore `  
  
Ignores a thread message by its block ID.  
This adds an "ignore" thread block targeted at the message.  
Ignored blocks are by default not returned when listing.   
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `notifications`

## `notifications ls`

**Usage:**
  
`textile [options] notifications ls `  
  
Lists notifications.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `notifications read`

**Usage:**
  
`textile [options] notifications read `  
  
Marks a notifiction as read by ID.  
"textile notifications read all" marks all as read.  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `peer`

**Usage:**
  
`textile [options] peer [peer`-options`]`  
  
Shows the local node's peer ID.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `ping`

**Usage:**
  
`textile [options] ping [ping`-options`]`  
  
Pings another peer on the network, returning online|offline.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `profile`

## `profile get`

**Usage:**
  
`textile [options] profile get `  
  
Gets the local node's public IPNS`-based` profile.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-p`, `--peer=`        Fetch a remote peer's public profile'.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `profile set`

**Usage:**
  
`textile [options] profile set `  
  
Sets public profile username and avatar. <avatar | username>  
  
Help Options:  
`-h`, `--help`      Show this help message  
  
Available commands:  
avatar    Set avatar  
username  Set username  
  
  
# `sub`

**Usage:**
  
`textile [options] sub [sub`-options`]`  
  
Subscribes to updates in a thread or all threads. An update is generated  
when a new block is added to a thread.  
  
There are several update types:  
  
`-`  JOIN  
`-`  ANNOUNCE  
`-`  LEAVE  
`-`  MESSAGE  
`-`  FILES  
`-`  COMMENT  
`-`  LIKE  
`-`  MERGE  
`-`  IGNORE  
`-`  FLAG  
  
Use the `--thread` option to subscribe to events emmited from a specific thread.  
  
Use the `--type` option to limit the output to specific update type(s).  
This option can be used multiple times, e.g., `--type` files `--type` comment.  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-t`, `--thread=`      Thread ID. Omit for all.  
`-k`, `--type=`        An update type to filter for. Omit for all.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
# `threads`

## `threads add`

**Usage:**
  
`textile [options] threads add `  
  
Adds and joins a new thread.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-k`, `--key=`         A locally unique key used by an app to identify this thread on  
recovery.  
`-o`, `--open`         Set the thread type to open (default private).  
`-s`, `--schema=`      Thread Schema filename. Superseded by built`-in` schema flags.  
`--photos`       Use the built`-in` photo Schema.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `threads ls`

**Usage:**
  
`textile [options] threads ls `  
  
Lists info on all threads.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `threads get`

**Usage:**
  
`textile [options] threads get `  
  
Gets and displays info about a thread.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `threads default`

**Usage:**
  
`textile [options] threads default `  
  
Gets and displays info about the default thread (if selected).  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `threads peers`

**Usage:**
  
`textile [options] threads peers `  
  
Lists all peers in a thread.  
Omit the `--thread` option to use the default thread (if selected).  
  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
`-t`, `--thread=`      Thread ID. Omit for default.  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  
  
## `threads rm`

**Usage:**
  
`textile [options] threads rm `  
  
Leaves and removes a thread.  
  
Help Options:  
`-h`, `--help`             Show this help message  
  
Command Options:  
  
Client Options:  
`--api=`         API address to use (default: http://127.0.0.1:40600)  
`--api-version=` API version to use (default: v0)  
  

*Command output generated by a [very hacking Python script](https://gist.github.com/carsonfarmer/03f12e205e346b4beda10ed813edfa7b)!*
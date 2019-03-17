In addition to [[messages|Messages]] and the various [[thread|Threads]] annotation [[blocks|Blocks]], Textile supports adding arbitrary files/data to threads via the `Files` block. Additionally, input data can be transformed (or [_milled_](https://github.com/textileio/go-textile/wiki/Schemas#Mills) in Textile speak) and validated in order to provide programmable structure to your thread data. Currently, the following input types are available: Raw data blobs, images, exif data, and JSON documents.

Thread data is built into an [IPLD](https://ipld.io/) merkle DAG structure (similar to a [merkle tree](https://en.wikipedia.org/wiki/Merkle_tree)) and stored separately from the block on IPFS. A `Files` block points to it's "data DAG"'s top-level hash.

The structure of the data DAG is determined by, and validated against, a DAG [[schema|Schemas]]. **A thread can have only one schema**. It has two main functions:

1. Define a Thread's data DAG structure
2. Define the order of _mills_ (transforms) needed to produce this structure from the input

To illustrate these functions, take a look at the builtin [_media_](https://github.com/textileio/go-textile/wiki/Default-Schemas#media) schema. Each link (`large`, `small`, `thumb`) produces a resized and encrypted image by leveraging the [image/resize](https://github.com/textileio/go-textile/wiki/Schemas#endpoints) mill. Notice that the `thumb` link uses the `large` as input. This means that `large` will need to milled before `thumb`. Once you understand how schemas and mills work, you can design complex workflows and structures for your applications.

In addition to the transformed bytes, a mill will produce a file _index_ object for every input:

| Key  | Type | Desc |
| ---- | ---- | ---- |
| `mill` | string | The _mill_ used to process the file (e.g., `/image/resize`, `/json`, etc |
| `checksum` | string | The pre-milled (md5) checksum of the input file |
| `source`| string | Source file CID |
| `opts` | string | md5 checksum of input mill options | 
| `hash` | string | CID hash of milled file |
| `key` | string | AES encryption key |
| `media` | string | Media type (e.g., `'application/json'`, `'image/jpeg'`) | 
| `name` | string | The name of the input file |
| `size` | int | The size of the milled file in bytes |
| `added` | datetime | The datetime the file was added to the thread |
| `meta` | JSON | Additional metadata |

File indexes are what most applications will interact with. They are the objects listed by the Files and Feed APIs. These objects are also used internally for various functions. For example, because good encryption is not deterministic, an input's checksum is used to de-duplicate encrypted data.

At this point, it should be clear that adding data to a thread results in a DAG defined by a schema. But how exactly is the data stored so as to be programmatically accessible to thread consumers? Let's take a closer look at the DAG produced by the builtin media schema:

![A files DAG](https://s3.amazonaws.com/textile.public/files.png)
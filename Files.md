In addition to [[Messages|Messages]] and the various [[Thread|Threads]] annotation [[blocks|Blocks]], Textile supports adding arbitrary files/data to Threads via the `Files` block. Files can (currently) range from raw data blobs, to images, to JSON documents.

The actual file/directory is build into an [IPLD](https://ipld.io/) Merkle DAG structure (similar to a [Merkle Tree](https://en.wikipedia.org/wiki/Merkle_tree)) and referenced by the `Files` block. That is to say, the files data is not kept "on-chain".

The resultant DAG must conform to the Thread's [[Schema|Schemas]]. Schemas are used to indicate how the raw input data is to be transformed, or in Textile speak, _milled_ ((see [[Mills|Schemas#Mills]])). For example, you can leverage the [image/resize](https://github.com/textileio/go-textile/wiki/Schemas#endpoints) _mill_ to resize and encrypt an image. Using a schema, you can design complex file and directory structures for your Threads.

In addition to the transformed bytes, a mill will produce a file _index_ object:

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

File indexes are what most applications will interact with. They are the objects listed by the Files API. These indexes are also used internally by various components. For example, because good encryption is not deterministic, an input's checksum is used to de-duplicate encrypted data.


In addition to [[Messages|Messages]] and the various [[Thread|Threads]] annotation [[Blocks|Blocks]], Textile supports adding arbitrary files/data to Threads. These Files are a specific type of Block update, and are required to conform to a Thread's [[Schema|Schemas]]. For most applications, Thread Files are the primary means of adding content to a Thread. Files can (currently) range from raw data 'Blobs', to Photos, to JSON documents. Adding additional File input types is as 'simple' as adding additional Mills.

Several steps are required to add a File (or directory of Files) to a Textile Thread. Firstly, a Schema must be defined for the given Thread (see [[Schemas|Schemas]] for details), then the File(s) must be Milled (see [[Mills|Schemas#Mills]]), and the milled output (a `Directory` which is a `map` of [`Files`](https://github.com/textileio/textile-go/blob/master/repo/model.go#L11)) is then added to the Thread. Here the milled Files's top-level CID hash is used as the 'target' argument (see [[Blocks|Blocks]] for details).

A `File` object itself has two components:

* A local index

To-do.

* The actual data

To-do.

The data model is represented by the table below.

#### Model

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
| `targets` | array | Array of target CIDs |

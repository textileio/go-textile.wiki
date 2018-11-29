A `File` API response (and the `f` link in a Textile DAG object) describes a _milled_ file. It contains the following key value pairs:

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

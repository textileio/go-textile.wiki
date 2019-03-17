Another more component of the Textile system is the concept of Schemas. Schemas are used to define how data is processed and its storage structure. You can think of Textile Schemas as something akin to [Transloadit Robots](https://transloadit.com/docs/transcoding/). Essentially, Textile uses these well-defined Schemas to describe what the Textile Peer should do with incoming Files. For example, the [[default Schema|Default-Schemas]] used in Textile Photos defines how images should be transformed and shared over IPFS. When developing with Textile, developers can define or reuse any number of custom schemas.

Schemas describe how a File or image is processed as a series of 'steps'. Using the default Textile [[camera roll schema|Default-Schemas#camera-roll]] as an example, it tells the Textile Peer to _resample_ and encrypt an image to `thumb`nail size, extract and encrypt the `exif` data into a JSON document using the raw input image, encrypt the `raw` image data (blob), and then store (`pin: true`) all of these output files on IPFS in a single 'folder' or DAG structure.

It is possible to specify highly complex file/object structures in this way, with dependencies between Schema Nodes (a Node describes a DAG node) and Links (a Link is a sub-node which can "use" input from other sub-nodes). The Textile Peer will automatically sort this 'graph' of dependencies (using [topological sorting](https://en.wikipedia.org/wiki/Topological_sorting)) and process the Mill steps in the correct order. Each Node or Link contains keys controlling whether its output (or child outputs) should be pinned, encrypted, and how it should be milled (Mill function and Options).

```
message Node {
    string name                        = 1;
    bool pin                           = 2;
    bool plaintext                     = 3;
    string mill                        = 4;
    map<string, string> opts           = 5;
    google.protobuf.Struct json_schema = 6;
    map<string, Link> links            = 8;
}
```
```
message Link {
    string use                         = 1;
    bool pin                           = 2;
    bool plaintext                     = 3;
    string mill                        = 4;
    map<string, string> opts           = 5;
    google.protobuf.Struct json_schema = 6;
}
```

# Mills

In order to fulfill a Textile Schema, input data will likely have to be processed by a _Mill_. A Textile Mill is simply an interface that provides a unique endpoint id, whether it supports encryption (most do/should), whether it will 'pin' its outputs by default, and the type of 'media' that it supports. For things like image processing mills (resize, extract EXIF) this would be `"image/*"` mime-types, whereas for a generic 'blob' type Mill, this might be `nil` (accepts anything). Additionally, a Mill will have a specific set of options that it supports, and of course, implement the actual function that performs the 'milling' or processing. This should take in 'raw' bytes, and return a `Result` object, which is simply a wrapper around a file byte array and its metadata (see below).

Depending on how the Schema is structured, Mills may be combined, run in series (i.e., one run on the output of a another) or parallel, etc. It is generally up to the client to satisfy the Schema via the requested Mills. For developers, adding new Mills is relatively straightforward, and only requires that they satisfy the specified Iinterface. This makes Schemas and Mills extremely powerful and flexible. For instance, Textile supports a generic JSON Mill, which is not currently used in Textile Photos, but provides a useful example for extending Textile with new Mills.

## Mill Interface

```
type Mill interface {
    ID() string
    Encrypt() bool
    Pin() bool
    AcceptMedia(media string) error
    Options(add map[string]interface{}) (string, error)
    Mill(input []byte, name string) (*Result, error)
}
```

# Results Object

```
type Result struct {
    File []byte
    Meta map[string]interface{}
}
```

# Endpoints

Currently, Textile supports five Mill 'endpoints' or methods: 
* `blob`: Takes a binary data blob, and optionally encrypts it, before adding to IPFS,
and returns a file object
* `schema`: Takes a JSON-based Schema, validates it, adds it to IPFS, and returns a file object
* `json`: Takes an input JSON document, validates it according to its schema.org definition,
optionally encrypts the output before adding to IPFS, and returns a file object
* `image/resize`: Takes an input image, and resizes/resamples it (optionally encrypting output),
before adding to IPFS, and returns a file object
* `image/exif`: Takes an input image, and extracts its EXIF data (optionally encrypting output),
before adding to IPFS, and returns a file object

See [[REST-API]] wiki entry for additional details and API parameters. It is also relatively easy to add new Mill endpoints. If you'd like to contribute new endpoints, or require a specific endpoint for your application or idea, please get in touch!
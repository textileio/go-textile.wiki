To-do.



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

# Default/Included Schemas

Textile includes several Schemas by default. These are used in the Textile Photos app, but also provide useful examples of real-world Schemas. These Schemas are listed below, along with some examples of JSON-type Schemas for reference.

## Media

Used for media posting and sharing

```
{
  "name": "media",
  "pin": true,
  "links": {
    "large": {
      "use": ":file",
      "mill": "/image/resize",
      "opts": {
        "width": "800",
        "quality": "80"
      }
    },
    "small": {
      "use": ":file",
      "mill": "/image/resize",
      "opts": {
        "width": "320",
        "quality": "80"
      }
    },
    "thumb": {
      "use": "large",
      "pin": true,
      "mill": "/image/resize",
      "opts": {
        "width": "100",
        "quality": "80"
      }
    }
  }
}
```

## Camera Roll

Used for backing up a user's mobile phone camera roll

```
{
  "name": "camera_roll",
  "pin": true,
  "links": {
    "raw": {
      "use": ":file",
      "mill": "/blob"
    },
    "exif": {
      "use": "raw",
      "mill": "/image/exif"
    },
    "thumb": {
      "use": "raw",
      "pin": true,
      "mill": "/image/resize",
      "opts": {
        "width": "320",
        "quality": "80"
      }
    }
  }
}
```

## Avatars

Used for creating and storing a user's avatar image

```
{
  "name": "avatar",
  "pin": true,
  "links": {
    "large": {
      "use": ":file",
      "pin": true,
      "plaintext": true,
      "mill": "/image/resize",
      "opts": {
        "width": "320",
        "quality": "75"
      }
    },
    "small": {
      "use": ":file",
      "pin": true,
      "plaintext": true,
      "mill": "/image/resize",
      "opts": {
        "width": "100",
        "quality": "75"
      }
    }
  }
}
```

## JSON-based
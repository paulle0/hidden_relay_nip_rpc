# Hidden relay nip rpc

This NIP defines a way to communicate with a hidden relay over nostr relays in a rpc style format. 


## Events

There are two core event kinds:

- `Request event`: 24194
- `Response event`: 24195

### Request and response event

Both the request and response events MUST contain one p tag, containing the public key of the other party the request or response is sent to. 
The response event MUST contain an e tag with the id of the request event it is responding to. 
Requests MUST contain an `encryption` tag. This version defines only `nip44_v2`.

Example request:

```js
{
    "kind": 24194,
    "tags": [
        ["encryption", "nip44_v2"],
        ["p", "..." ] // public key of the requestee
        // ...
    ],
    "content": nip44_encrypt({ // Encryption type corresponds to the `encryption` tag.
        "method": "...", // method, string
        "params": { // params, object
            "...": "..." // command-related data
        }
    }),
}
```

Example response:

```js
{
    "kind": 24195,
    "tags": [
        ["p", "..." ], // public key of the requestor
        ["e", "..."] // id of the request event this is responding to
        // ...
    ],
    "content": nip44_encrypt({ // Encrypted using the scheme requested by the requestor.
        "result_type": "...", //indicates the structure of the result field
        "error": { //object, only present in case of error
            "code": "...", //string error code, see below
            "message": "human readable error message"
        },
        "result": { // object, only present if successful
            "...": "..." // command-related data
        }
    })
    // ...
}
```

The `result_type` field MUST contain the name of the method that this event is responding to.
The `error` field MUST contain a `message` field with a human readable error message and a `code` field with the error code if the command was not successful.
A successful response MUST contain `result` and SHOULD omit `error`. A failed response MUST contain `error` and SHOULD omit `result`. Receivers MUST treat a field that is `null` the same as a missing field.

Clients and hidden relays MUST ignore unknown fields, and clients MUST treat unknown error codes as `ERROR`.

The concrete values for the "method", "params", "result_type", "error", "result" - fields are defined below under commands.

### Validation and processing

Clients MUST ignore a response unless its signature is valid, its `pubkey` is the hidden relay's public key, and its `e` tag references one of the client's own pending requests. Clients MUST also verify the id and signature of every event contained in a response. 

The hidden relay MUST verify the signature of each request, and SHOULD ignore requests whose `created_at` differs from its current time by more than 120 seconds. A request received through several rendezvous relays MUST be processed only once, identified by its event id.

As requests and responses are ephemeral, either can be lost. Clients SHOULD use a timeout and MAY then send a new request.

This NIP does not provide live subscriptions.


## Commands

### `request_events`

Description: Request events from the hidden relay.

Request:
```yaml
{
    "method": "request_events",
    "params": {
        "filters": [<filter such as defined in NIP01>, <filter>, ...] // filters such as defined in NIP01
    }
}
```

Response:
(If the response is too big for the rendezvous relay, the events array MUST be split across multiple response events using seq and total. Individual events MUST NOT be split.)
```yaml
{
    "result_type": "request_events",
    "result": {
        "seq": 0,  // starts at 0, +1 per addition part of response
        "total": <the count of all seq-parts>,
        "events": [<event JSON>, <event JSON>, ...] // array of events that match the request filter
    }
}
```

Errors:
- `ERROR`: For all errors. Plus human readable error message for the error case.

### `publish_events`

Description: Publish events on hidden relay.

Request:
```yaml
{
    "method": "publish_events",
    "params": {
        "events": [<event JSON>, <event JSON>, ...]
    }
}
```

Response:
```yaml
{
    "result_type": "publish_events",
    "result": {
        "results": [
            { "id": "<event id>", "accepted": <true or false>, "message": "<message code>" },
            { ... },
            ...
        ] // `results` MUST contain exactly one entry per submitted event, in the same order. `accepted` and `message` have the same meaning as in the NIP-01 `OK` message.
    }
}
```

Errors:
- `ERROR`: For all errors. Plus human readable error message for the error case.

### `request_file`

Description: Request a file from the hidden relay.

Request:
```yaml
{
    "method": "request_file",
    "params": {
        "sha256": "<hash of the file>",
        "type": "<MIME-type"
    }
}
```

Response:
(If the response is too big for the rendezvous relay, the file-data MUST be split across multiple response events using seq and total.)
```yaml
{
    "result_type": "request_file",
    "result": {
        "seq": 0,  // starts at 0, +1 per addition part of response
        "total": <the count of all seq-parts>,
        "file": "<base64 encoded file-data (seq x)>"  // file data that matches the sha256-hash
    }
}
```

Errors:
- `ERROR`: For all errors. Plus human readable error message for the error case.

### `publish_file`

Description: Publish file on hidden relay.

Request:
(If the request is too big for the rendezvous relay, the file-data MUST be split across multiple request events using seq and total. The following request events (with seq>0), MUST reference the first request event (seq=0) with an "e"-tag pointing to the first request event.)
```yaml
{
    "method": "publish_file",
    "params": {
        "seq": 0,  // starts at 0, +1 per addition part of response
        "total": <the count of all seq-parts>,
        "sha256": "<hash of the file>",
        "type": "<MIME-type",
        "file": "<base64 encoded file-data (seq x)>"
    }
}
```

Response:
```yaml
{
    "result_type": "publish_file",
    "result": {
        "sha256": "<hash of the file>"
        "accepted": <true or false>, // ccepted: true means accepted, false means denied 
        "message": "<message code>" // message: corresponding message-code
}
```

Errors:
- `ERROR`: For all errors. Plus human readable error message for the error case.


## NRV Bech32

A hidden relay can be displayed and shared as a bech32 string with the prefix
`nrv`, encoded with TLV as defined in NIP-19:

- `0`: the 32-byte public key of the hidden relay. MUST appear exactly once.
- `1`: the URL of a rendezvous relay the hidden relay listens on, encoded as
  ASCII. MUST appear at least once and MAY be repeated.
  
Where an event references a relay in an `r` tag, a hidden relay can be referenced by its `nrv` string instead of a URL: `["r", "nrv1..."]`.

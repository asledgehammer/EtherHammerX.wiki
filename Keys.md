## Keys

Keys in EtherHammerX are combined from two fragments:

- Server Fragment - A server-side generated fragment that's passed to the client during a key-swap heartbeat or handshake.
- Client Fragment - A client-side generated fragment that's joined with the server fragement and is audited on the server-side.

When combined, these fragments build a whole key which is used to encrypt network traffic for the framework. With heartbeats enabled, each update will generate a new key.

The key profile is set in `config.lua` under the `KEY` property. E.G: `KEY = "<KEY_ID>"`.
The filenames must be:
- Client: `keys/<KEY_ID>_client.lua`
- Server: `keys/<KEY_ID>_server.lua`

### Server Fragments

The server fragment does not have any restrictions. It can be entirely random or it can be predictable. This is up to the implementation.

```lua
--- Example: basic_server.lua

--- @type Random | nil
local rand;

--- @param player IsoPlayer The player object the key-fragment is for.
---
--- @return string keyFragment The fragment result.
return function(player)
    -- Create seeded-random based on player-data.
    if not rand then
        rand = newrandom();
        rand:seed(A_NUMBERIC_VALUE);
    end
    -- Do something with random and return it.
    return 'result';
end
```

### Client Fragments

The client fragment does have restrictions. When a client generates a fragment, it must match an exact result on the server, so blindly-generated results such as unseeded random values will fail. In order to make these keys stronger, consider using a synchronized `newrandom()` like so:

```lua
--- Example: basic_client.lua

--- @type Random | nil
local rand;

--- @param player IsoPlayer The player object the key-fragment is for.
---
--- @return string keyFragment The fragment result.
return function(player)
    -- Create seeded-random based on player-data.
    if not rand then
        rand = newrandom();
        rand:seed(A_NUMBERIC_VALUE);
    end
    -- Do something with random and return it.
    return 'result';
end
```

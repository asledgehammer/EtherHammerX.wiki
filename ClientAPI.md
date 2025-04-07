## Client API

The client-side API for EtherHammerX houses helper functions for spotting cheats
in the client. It is passed as a `readonly` table with static functions to call in modules.

### ticketExists(author, message, callback)

Checks if a ticket with a username and message exists on the server.

Parameters:
- `author: string` - The username of the player.
- `message: string` -  The body text of the ticket.
- `callback: fun(result: boolean): void` - Called after checking if the ticket exists.

> Returns `true` if the ticket exists.
> ```lua
> boolean
> ```

### submitTicket(message, callback)

Submits a hack ticket & kicks the player from the server.

Parameters:
- `message: string` - The body text of the ticket.
- `callback: fun(): void` - Called after submitting the ticket.

### disconnect()

Only perform the actual kick here. We want to check and see if a ticket exists first with our message. (This prevents ticket spamming the server)

### isDisconnected()

> Returns `true` if the API call to disconnect the player is invoked.

### report(type, reason, disconnect)

Reports a cheat to the server.

Parameters:
- `type: string` - The type of cheat.
- `reason?: string` - (Optional) Additional information about the detection of the cheat.
- `disconnect?: boolean` - (Optional) Disconnect the player after reporting.

### getGlobalClasses()

> Returns an array of class-names as stored in the global namespace and their assigned static `Type` field name.
> ```lua
> { globalName: string, typeName: string }[]
> ```

### getGlobalTables()

> Returns the table names stored as `_G[<TABLE_NAME>]`. 
> ```lua
> string[]
> ```

### getGlobalFunctions()

> Returns the function names stored as `_G[<FUNCTION_NAME>]`.
> ```lua
> string[]
> ```

### printGlobalClasses()

Prints all IndieStone Lua-classes detected in the Lua global namespace. (Useful for module development)

> **NOTE**: IndieStone Lua-classes are defined with a `derive()` method and a `Type: string` static field.

### printGlobalTables()

Prints all tables detected in the Lua global namespace. (Useful for module development)

### printGlobalFunctions()

Prints all functions detected in the Lua global namespace. (Useful for module development)


### arrayContains(array, value)

Checks if an array contains a value.

Parameters:
- `array: any[]` - The array to test.
- `values: any` - The value to test.

> Returns `true` if the value is inside the array.
> ```lua
> boolean
> ```

### anyExists(array, values)

Parameters:
- `array: any[]` - The array to test.
- `values: any[]` - The values to test.

Checks if one or more values exists in an array.

> Returns `true` if atleast 1 value is inside the array.
> ```lua
> boolean
> ```
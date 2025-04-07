## Configuration

```lua
--- @class EtherHammerXModuleConfiguration
--- @field name string
--- @field runOnce boolean
--- @field options table<string,any>
```
- <MODULE_ID> (string)

    The ID string for the module. This is the name of the module's file. E.G: `modules/<MODULE_ID>.lua`.

- runOnce (boolean)

    Set to true to only run once EtherHammerX loads on a client. If not, the module runs everytime the client is pinged. This option is useful for modules that requires constant monitoring such as lighting hack detection for when the player steps into a new `IsoGridSquare`.

- name (string)

    The formal name of the module.

## Example Module

### Module Configuration
```lua
return {
    --- @type table<string,EtherHammerXModuleConfiguration>
    MODULES = {
        MY_MODULE_ID = {
            name = 'My Module',
            runOnce = false,
            options = {
                custom_option = 'custom_value'
            }
        },
        -- (Other modules)
    }
};
```

### Module Code

```lua
--- @param api EtherHammerXClientAPI
--- @param options table<string,any> This is the options that is defined in `config.lua`.
---
--- @return void
return function(api, options)

end
```

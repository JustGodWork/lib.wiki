---

# lib


```lua
table
```


---

# lib.cache


```lua
table
```


---

# lib.cache.type


```lua
function
```


---

# lib.color


```lua
table
```


---

# lib.color.get_current


```lua
function
```


---

# lib.config

## class


```lua
table
```

## default


```lua
table<string, Config>
```

## get


```lua
function
```

## get_sub


```lua
function
```

## get_valid


```lua
function
```

## get_valid_sub


```lua
function
```

## register


```lua
function
```

## register_sub


```lua
function
```


---

# lib.config


```lua
lib.config
```


---

# lib.config.class


```lua
table
```


---

# lib.config.class.config


```lua
Config|fun(value: any, valueType: string, secondaryType: string, parent: Config):Config
```


---

# lib.config.default


```lua
{ [string]: Config }
```


---

# lib.config.get


```lua
function
```


---

# lib.config.get_sub


```lua
function
```


---

# lib.config.get_valid


```lua
function
```


---

# lib.config.get_valid_sub


```lua
function
```


---

# lib.config.register


```lua
function
```


---

# lib.config.register_sub


```lua
function
```


---

# lib.current_resource


```lua
unknown
```


---

# lib.debug


```lua
boolean
```


---

# lib.entity


```lua
table
```


---

# lib.entity.is_model_loaded


```lua
function
```


---

# lib.entity.release_model


```lua
function
```


---

# lib.entity.request_model


```lua
function
```


---

# lib.enums


```lua
table
```


---

# lib.events


```lua
table
```


---

# lib.events.emit


```lua
fun(eventName: string, ...any):void|fun(eventName: string, src: boolean|number, ...any):void|lib.events.emit
```


---

# lib.events.emit

## broadcast


```lua
fun(eventName: string, ...any):void
```

## callback


```lua
fun(eventName: string, src: number, callback: fun(...any), ...any):fun(eventName: string, callback: fun(...any), ...any):void|void
```

## net


```lua
fun(eventName: string, ...any)|fun(eventName: string, src: boolean|number, ...any)
```


---

# lib.events.on

## callback


```lua
fun(eventName: string, callback: fun(response: fun(...any), ...any)|fun(src: number, response: fun(...any), ...any), ...any)
```

## net


```lua
fun(eventName: string, callback: fun(...any)|fun(src: boolean|number, ...any)):eventData
```

## secure


```lua
fun(eventName: string, callback: fun(...any)|fun(src: boolean|number, ...any)):eventData
```


---

# lib.events.on


```lua
fun(eventName: string, callback: fun(...any):fun(src: boolean|number, ...any):void|void):eventData|lib.events.on
```


---

# lib.events.remove


```lua
function
```


---

# lib.events.safe_callback


```lua
fun(eventName: string, callback: fun(...any), ...any)
```


---

# lib.game


```lua
table
```


---

# lib.game.crash


```lua
function
```


---

# lib.game.hash


```lua
function
```


---

# lib.game.input


```lua
function
```


---

# lib.game.loaded


```lua
function
```


---

# lib.game.notification


```lua
function
```


---

# lib.get_required_resource


```lua
function lib.get_required_resource()
  -> string
```


---

# lib.is_server


```lua
unknown
```


---

# lib.kvp


```lua
table
```


---

# lib.kvp.get_type


```lua
function
```


---

# lib.kvp.get_value


```lua
function
```


---

# lib.name


```lua
string
```


---

# lib.set_required_resource


```lua
function lib.set_required_resource(resource?: string)
```


---

# lib.system


```lua
table
```


---

# lib.system.class


```lua
Class
```


---

# lib.system.console


```lua
console
```


---

# lib.system.modules


```lua
table
```


---

# lib.system.modules.async


```lua
async|fun(callback: function):void
```


---

# lib.system.modules.classes


```lua
table
```


---

# lib.system.modules.classes.events


```lua
EventEmitter|fun():EventEmitter
```


---

# lib.system.modules.locale


```lua
Locale
```


---

# lib.system.modules.math




[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math)



```lua
mathlib
```


---

# lib.system.modules.string




[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string)



```lua
stringlib
```


---

# lib.system.modules.table




[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-table)



```lua
tablelib
```


---

# lib.system.modules.uuid


```lua
function
```


---
# Map

## Constructor


```lua
(method) Map:Constructor()
```

## data


```lua
table<string, any>
```

## filter


```lua
(method) Map:filter(callback: fun(key: string, value: any):boolean)
  -> Map
```

## forEach


```lua
(method) Map:forEach(callback: fun(key: string, value: any):any)
  -> Map
```

## get


```lua
(method) Map:get(key: string)
  -> any
```

## has


```lua
(method) Map:has(key: string)
  -> boolean
```

## keys


```lua
(method) Map:keys(callback?: fun(key: string):void)
  -> table<string, any>
```

## map


```lua
(method) Map:map(callback: fun(key: string, value: any):any)
  -> Map
```

## predicate


```lua
(method) Map:predicate(callback: fun(key: string, value: any):boolean)
  -> boolean
```

## remove


```lua
(method) Map:remove(key: string)
  -> boolean
```

## set


```lua
(method) Map:set(key: string, value: any)
  -> Map
```

## values


```lua
(method) Map:values(callback?: fun(value: any):void)
  -> table<string, any>
```
# List

## Constructor


```lua
(method) List:Constructor()
```

## add


```lua
(method) List:add(value: any)
  -> List
```

## at


```lua
(method) List:at(index: number)
  -> any
```

## contains


```lua
(method) List:contains(callback: fun(value: any):boolean)
  -> boolean
```

## data


```lua
table<number, any>
```

## find


```lua
(method) List:find(callback: fun(value: any):boolean)
  -> any
```

## forEach


```lua
(method) List:forEach(callback: fun(index: number, value: any))
  -> List
```

## index


```lua
(method) List:index(value: any)
  -> number|nil
```

## list


```lua
(method) List:list(callback: fun(index: number, value: any):any)
  -> List
```

## remove


```lua
(method) List:remove(index: number)
  -> List
```
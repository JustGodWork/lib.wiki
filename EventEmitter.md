---

# EventEmitter


```lua
BaseObject
```


---

# EventEmitter

## Constructor


```lua
(method) EventEmitter:Constructor()
```

## emit


```lua
(method) EventEmitter:emit(eventName: string, ...any)
```

## events


```lua
table<string, table<number, fun(...vararg)>>
```

## on


```lua
(method) EventEmitter:on(eventName: string, callback: fun(...vararg))
  -> table
```

## remove


```lua
(method) EventEmitter:remove(eventData: table)
```
# BaseObject

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
fun():BaseObject
```

## GetMetatable


```lua
(method) BaseObject:GetMetatable()
  -> table
```

## GetType


```lua
(method) BaseObject:GetType()
  -> string
```

## GetValue


```lua
(method) BaseObject:GetValue(key: string)
  -> any
```

## IsInstanceOf


```lua
(method) BaseObject:IsInstanceOf(class_name: string|BaseObject)
  -> boolean
```

## SetToString


```lua
(method) BaseObject:SetToString(name: string)
  -> BaseObject
```

## SetValue


```lua
(method) BaseObject:SetValue(key: string, value: any)
```

## ToString


```lua
(method) BaseObject:ToString()
  -> string
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```
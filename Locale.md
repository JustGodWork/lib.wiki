# Locale

## Constructor


```lua
(method) Locale:Constructor()
```

## ConvertStr


```lua
(method) Locale:ConvertStr(str: string, ...any)
  -> string
```

 Translate string

## Register


```lua
(method) Locale:Register(name: string, data: table)
  -> Locale
```

## Translate


```lua
(method) Locale:Translate(str: string, ...any)
  -> string
```

## color


```lua
string
```

## lang


```lua
string
```

## locales


```lua
table<string, table<string, string>>
```

# _C


```lua
function _C(lang: string, data: table)
  -> Locale
```

# _U


```lua
function _U(str: string, ...any)
  -> string
```
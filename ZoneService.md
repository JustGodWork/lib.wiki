# ZoneService

## Constructor


```lua
(method) ZoneService:Constructor()
```

## Get


```lua
(method) ZoneService:Get(id: string)
  -> InternalZone
```

## GetAll


```lua
(method) ZoneService:GetAll()
  -> table<string, InternalZone>
```

## GetAllByResource


```lua
(method) ZoneService:GetAllByResource(resource: string)
  -> table<string, InternalZone>|nil
```

## GetByResource


```lua
(method) ZoneService:GetByResource(resource: string, id: string)
  -> table<string, InternalZone>
  2. number
```

## Register


```lua
(method) ZoneService:Register(zone: Zone)
```

## Remove


```lua
(method) ZoneService:Remove(id: string)
```

## RemoveByResource


```lua
(method) ZoneService:RemoveByResource(resource: string)
```

## resources


```lua
table<string, string[]>
```

## zones


```lua
table<string, InternalZone>
```
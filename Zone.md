# Zone

## AddAction


```lua
(method) Zone:AddAction(action: fun(self: Zone))
  -> Zone
```

## AddMarker


```lua
(method) Zone:AddMarker(marker: Marker|MarkerCircle)
  -> Marker|MarkerCircle
```

## AddRadius


```lua
(method) Zone:AddRadius()
  -> ZoneRadius
```

## Constructor


```lua
(method) Zone:Constructor()
```

## Get


```lua
function Zone.Get(id: string)
  -> Zone
```

## GetAll


```lua
function Zone.GetAll()
  -> table<string, Zone>
```

## OnEnter


```lua
(method) Zone:OnEnter(callback: fun(self: Zone))
  -> Zone
```

## OnExit


```lua
(method) Zone:OnExit(callback: fun(self: Zone))
  -> Zone
```

## RemoveMarker


```lua
(method) Zone:RemoveMarker(marker: Marker|MarkerCircle)
  -> Zone
```

## RemoveRadius


```lua
(method) Zone:RemoveRadius(radius: ZoneRadius)
  -> Zone
```

## SetPosition


```lua
(method) Zone:SetPosition(position: vector3)
  -> Zone
```

## SetSize


```lua
(method) Zone:SetSize(size: number)
  -> Zone
```

## Start


```lua
(method) Zone:Start()
```

 Should not be called directly.

## Stop


```lua
(method) Zone:Stop()
```

 Should not be called directly.

## actions


```lua
List
```

## active


```lua
boolean
```

## id


```lua
string
```

## markers


```lua
Map
```

## metadata


```lua
Map
```

## position


```lua
vector3
```

## radius


```lua
Map
```

## resource


```lua
string
```

## size


```lua
number
```
# AddText

AddText

 Reference : Frazzle <3


```lua
function AddText(str: string)
```


---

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


---

# Class

## GetMetatable


```lua
function Class.GetMetatable(var: any)
  -> table|nil
```

## GetName


```lua
function Class.GetName(var: any)
  -> string|nil
```

## HasMetatable


```lua
function Class.HasMetatable(var: any)
  -> boolean
```

## IsInstance


```lua
function Class.IsInstance(var: any)
  -> boolean
```

## IsInstanceOf


```lua
function Class.IsInstanceOf(var: any, class: string|BaseObject)
  -> boolean
```

## IsSingleton


```lua
function Class.IsSingleton(var: any)
  -> boolean
```

## IsValid


```lua
function Class.IsValid(var: any)
  -> boolean
```

## extends


```lua
function
```

## new


```lua
function
```

## require


```lua
function
```

## singleton


```lua
function
```

## singleton_require


```lua
function
```


---

# Class


```lua
Class
```


---

# Class.GetMetatable


```lua
function Class.GetMetatable(var: any)
  -> table|nil
```


---

# Class.GetName


```lua
function Class.GetName(var: any)
  -> string|nil
```


---

# Class.HasMetatable


```lua
function Class.HasMetatable(var: any)
  -> boolean
```


---

# Class.IsInstance


```lua
function Class.IsInstance(var: any)
  -> boolean
```


---

# Class.IsInstanceOf


```lua
function Class.IsInstanceOf(var: any, class: string|BaseObject)
  -> boolean
```


---

# Class.IsSingleton


```lua
function Class.IsSingleton(var: any)
  -> boolean
```


---

# Class.IsValid


```lua
function Class.IsValid(var: any)
  -> boolean
```


---

# Class.extends


```lua
function
```


---

# Class.new


```lua
function
```


---

# Class.require


```lua
function
```


---

# Class.singleton


```lua
function
```


---

# Class.singleton_require


```lua
function
```


---

# Color

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) Color:Constructor(r: number, g: number, b: number, a: number)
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

## a


```lua
number
```

## b


```lua
number
```

## g


```lua
number
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## r


```lua
number
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```


---

# Color


```lua
BaseObject
```


---

# Color.Constructor


```lua
(method) Color:Constructor(r: number, g: number, b: number, a: number)
```


---

# Color.a


```lua
number
```


---

# Color.b


```lua
number
```


---

# Color.g


```lua
number
```


---

# Color.r


```lua
number
```


---

# Config

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) Config:Constructor(value: any, valueType: string, secondaryType: string, parent: any)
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

## data


```lua
Config[]
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## secondary_type


```lua
string
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```

## type


```lua
string
```

## value


```lua
any
```


---

# Config


```lua
table
```


---

# Entity

## get


```lua
fun(self: StateBag, key: string):any
```

## set


```lua
fun(self: StateBag, key: string, value: any, replicated: boolean):void
```


---

# Enum


---

# EventEmitter

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) EventEmitter:Constructor()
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

## emit


```lua
(method) EventEmitter:emit(eventName: string, ...any)
  -> nil
```

## events


```lua
table<string, table<number, fun(...vararg)>>
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## on


```lua
(method) EventEmitter:on(eventName: string, callback: fun(...vararg))
  -> table
```

## remove


```lua
(method) EventEmitter:remove(eventData: table)
  -> nil
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```


---

# EventEmitter


```lua
BaseObject
```


---

# EventEmitter.Constructor


```lua
(method) EventEmitter:Constructor()
```


---

# EventEmitter.emit


```lua
(method) EventEmitter:emit(eventName: string, ...any)
  -> nil
```


---

# EventEmitter.events


```lua
{ [string]: table<number, fun(...vararg)> }
```


---

# EventEmitter.on


```lua
(method) EventEmitter:on(eventName: string, callback: fun(...vararg))
  -> table
```


---

# EventEmitter.remove


```lua
(method) EventEmitter:remove(eventData: table)
  -> nil
```


---

# GetLineCount

GetLineCount

 Reference : Frazzle <3


```lua
function GetLineCount(Text: string, X: number, Y: number, Font: number, Scale: number, R: number, G: number, B: number, A: number, Alignment: string, DropShadow: boolean, Outline: boolean, WordWrap: number)
  -> function
```


---

# GlobalState

## get


```lua
fun(self: StateBag, key: string):any
```

## set


```lua
fun(self: StateBag, key: string, value: any, replicated: boolean):void
```


---

# InternalZone

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) InternalZone:Constructor(id: string, resource: string)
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

## active


```lua
boolean
```

## id


```lua
string
```

## metadata


```lua
Map
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## position


```lua
vector3
```

## resource


```lua
string
```

## size


```lua
number
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```


---

# List

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) List:Constructor()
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

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## remove


```lua
(method) List:remove(index: number)
  -> List
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```


---

# List


```lua
BaseObject
```


---

# List.Constructor


```lua
(method) List:Constructor()
```


---

# List.add


```lua
(method) List:add(value: any)
  -> List
```


---

# List.at


```lua
(method) List:at(index: number)
  -> any
```


---

# List.contains


```lua
(method) List:contains(callback: fun(value: any):boolean)
  -> boolean
```


---

# List.data


```lua
{ [number]: any }
```


---

# List.find


```lua
(method) List:find(callback: fun(value: any):boolean)
  -> any
```


---

# List.forEach


```lua
(method) List:forEach(callback: fun(index: number, value: any))
  -> List
```


---

# List.index


```lua
(method) List:index(value: any)
  -> number|nil
```


---

# List.list


```lua
(method) List:list(callback: fun(index: number, value: any):any)
  -> List
```


---

# List.remove


```lua
(method) List:remove(index: number)
  -> List
```


---

# LocalPlayer

## get


```lua
fun(self: StateBag, key: string):any
```

## set


```lua
fun(self: StateBag, key: string, value: any, replicated: boolean):void
```


---

# Locale

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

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

## Register


```lua
(method) Locale:Register(name: string, data: table)
  -> Locale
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


---

# Locale


```lua
BaseObject
```


---

# Map


```lua
BaseObject
```


---

# Map

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) Map:Constructor()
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

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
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

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```

## values


```lua
(method) Map:values(callback?: fun(value: any):void)
  -> table<string, any>
```


---

# Map.Constructor


```lua
(method) Map:Constructor()
```


---

# Map.data


```lua
{ [string]: any }
```


---

# Map.filter


```lua
(method) Map:filter(callback: fun(key: string, value: any):boolean)
  -> Map
```


---

# Map.forEach


```lua
(method) Map:forEach(callback: fun(key: string, value: any):any)
  -> Map
```


---

# Map.get


```lua
(method) Map:get(key: string)
  -> any
```


---

# Map.has


```lua
(method) Map:has(key: string)
  -> boolean
```


---

# Map.keys


```lua
(method) Map:keys(callback?: fun(key: string):void)
  -> table<string, any>
```


---

# Map.map


```lua
(method) Map:map(callback: fun(key: string, value: any):any)
  -> Map
```


---

# Map.predicate


```lua
(method) Map:predicate(callback: fun(key: string, value: any):boolean)
  -> boolean
```


---

# Map.remove


```lua
(method) Map:remove(key: string)
  -> boolean
```


---

# Map.set


```lua
(method) Map:set(key: string, value: any)
  -> Map
```


---

# Map.values


```lua
(method) Map:values(callback?: fun(value: any):void)
  -> table<string, any>
```


---

# Marker

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) Marker:Constructor(eMarkerType?: eMarkerType, position?: vector3, direction?: vector3, rotation?: vector3, scale?: vector3, color?: Color, bobUpAndDown?: boolean, faceCamera?: boolean, rotate?: boolean, textureDict?: string, textureName?: string, drawOnEnts?: boolean)
```

## Draw


```lua
(method) Marker:Draw()
```

Draw the marker with the current settings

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

## SetBobUpAndDown


```lua
(method) Marker:SetBobUpAndDown(bobUpAndDown: boolean)
  -> Marker
```

## SetColor


```lua
(method) Marker:SetColor(color: Color)
  -> Marker
```

## SetDirection


```lua
(method) Marker:SetDirection(direction: vector3)
  -> Marker
```

## SetDrawOnEnts


```lua
(method) Marker:SetDrawOnEnts(drawOnEnts: boolean)
  -> Marker
```

## SetFaceCamera


```lua
(method) Marker:SetFaceCamera(faceCamera: boolean)
  -> Marker
```

## SetPosition


```lua
(method) Marker:SetPosition(position: vector3)
  -> Marker
```

## SetRotate


```lua
(method) Marker:SetRotate(rotate: boolean)
  -> Marker
```

## SetRotation


```lua
(method) Marker:SetRotation(rotation: vector3)
  -> Marker
```

## SetScale


```lua
(method) Marker:SetScale(scale: vector3)
  -> Marker
```

## SetTextureDict


```lua
(method) Marker:SetTextureDict(textureDict: string)
  -> Marker
```

## SetTextureName


```lua
(method) Marker:SetTextureName(textureName: string)
  -> Marker
```

## SetToString


```lua
(method) BaseObject:SetToString(name: string)
  -> BaseObject
```

## SetType


```lua
(method) Marker:SetType(eMarkerType: eMarkerType)
  -> Marker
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

## bobUpAndDown


```lua
boolean
```

## color


```lua
Color
```

## direction


```lua
Direction
```

## drawOnEnts


```lua
boolean
```

## faceCamera


```lua
boolean
```

## id


```lua
string
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## p19


```lua
number
```

## position


```lua
vector3
```

## rotate


```lua
boolean
```

## rotation


```lua
Rotation
```

## scale


```lua
Scale
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```

## textureDict


```lua
string
```

## textureName


```lua
string
```

## type


```lua
eMarkerType
```


---

# MarkerCircle

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) MarkerCircle:Constructor()
```

## Draw


```lua
(method) Marker:Draw()
```

Draw the marker with the current settings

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

## SetBobUpAndDown


```lua
(method) Marker:SetBobUpAndDown(bobUpAndDown: boolean)
  -> Marker
```

## SetColor


```lua
(method) Marker:SetColor(color: Color)
  -> Marker
```

## SetDirection


```lua
(method) Marker:SetDirection(direction: vector3)
  -> Marker
```

## SetDrawOnEnts


```lua
(method) Marker:SetDrawOnEnts(drawOnEnts: boolean)
  -> Marker
```

## SetFaceCamera


```lua
(method) Marker:SetFaceCamera(faceCamera: boolean)
  -> Marker
```

## SetPosition


```lua
(method) Marker:SetPosition(position: vector3)
  -> Marker
```

## SetRotate


```lua
(method) Marker:SetRotate(rotate: boolean)
  -> Marker
```

## SetRotation


```lua
(method) Marker:SetRotation(rotation: vector3)
  -> Marker
```

## SetScale


```lua
(method) Marker:SetScale(scale: vector3)
  -> Marker
```

## SetTextureDict


```lua
(method) Marker:SetTextureDict(textureDict: string)
  -> Marker
```

## SetTextureName


```lua
(method) Marker:SetTextureName(textureName: string)
  -> Marker
```

## SetToString


```lua
(method) BaseObject:SetToString(name: string)
  -> BaseObject
```

## SetType


```lua
(method) Marker:SetType(eMarkerType: eMarkerType)
  -> Marker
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

## bobUpAndDown


```lua
boolean
```

## color


```lua
Color
```

## direction


```lua
Direction
```

## drawOnEnts


```lua
boolean
```

## faceCamera


```lua
boolean
```

## id


```lua
string
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## p19


```lua
number
```

## position


```lua
vector3
```

## rotate


```lua
boolean
```

## rotation


```lua
Rotation
```

## scale


```lua
Scale
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```

## textureDict


```lua
string
```

## textureName


```lua
string
```

## type


```lua
eMarkerType
```


---

# MeasureStringWidth

MeasureStringWidth

 Reference : Frazzle <3


```lua
function MeasureStringWidth(str: string, font: number, scale: number)
  -> _G
```


---

# Panel


---

# Player

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) Player:Constructor()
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

## age


```lua
number
```

## get


```lua
fun(self: StateBag, key: string):any
```

## is_admin


```lua
boolean
```

## name


```lua
string
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## set


```lua
fun(self: StateBag, key: string, value: any, replicated: boolean):void
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```


---

# Settings


---

# StateBag

## get


```lua
fun(self: StateBag, key: string):any
```

## set


```lua
fun(self: StateBag, key: string, value: any, replicated: boolean):void
```


---

# StringToArray

StringToArray

 Reference : Frazzle <3


```lua
function StringToArray(str: string)
  -> table
  2. number
```


---

# UIItems


```lua
BaseObject
```


---

# UIItems

## Button


```lua
(method) UIItems:Button(Label: string, Description: string, Style: table, Enabled: boolean, Action: any, Submenu: UIMenu)
  -> nil
```

ButtonWithStyle

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Checkbox


```lua
(method) UIItems:Checkbox(Label: any, Description: any, Checked: any, Style: any, Actions: any)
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

## Line


```lua
(method) UIItems:Line()
```

## List


```lua
(method) UIItems:List(Label: any, Items: any, Index: any, Description: any, Style: any, Enabled: any, Actions: any, Submenu: any)
```

## Separator


```lua
(method) UIItems:Separator(Label: any)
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

## Slider


```lua
(method) UIItems:Slider(Label: any, ProgressStart: any, ProgressMax: any, Description: any, Divider: any, Style: any, Enabled: any, Actions: any)
```

## SliderProgress


```lua
(method) UIItems:SliderProgress(Label: string, ProgressStart: number, ProgressMax: number, Description: string, Style: any, Enabled: boolean, Actions: any)
```

Slider

## ToString


```lua
(method) BaseObject:ToString()
  -> string
```

## UISliderHeritage


```lua
(method) UIItems:UISliderHeritage(Label: any, ItemIndex: any, Description: any, Actions: any, Value: any)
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


---

# UIItems.Button

ButtonWithStyle


```lua
(method) UIItems:Button(Label: string, Description: string, Style: table, Enabled: boolean, Action: any, Submenu: UIMenu)
  -> nil
```


---

# UIItems.Checkbox


```lua
(method) UIItems:Checkbox(Label: any, Description: any, Checked: any, Style: any, Actions: any)
```


---

# UIItems.Line


```lua
(method) UIItems:Line()
```


---

# UIItems.List


```lua
(method) UIItems:List(Label: any, Items: any, Index: any, Description: any, Style: any, Enabled: any, Actions: any, Submenu: any)
```


---

# UIItems.Separator


```lua
(method) UIItems:Separator(Label: any)
```


---

# UIItems.Slider


```lua
(method) UIItems:Slider(Label: any, ProgressStart: any, ProgressMax: any, Description: any, Divider: any, Style: any, Enabled: any, Actions: any)
```


---

# UIItems.SliderProgress

Slider


```lua
(method) UIItems:SliderProgress(Label: string, ProgressStart: number, ProgressMax: number, Description: string, Style: any, Enabled: boolean, Actions: any)
```


---

# UIItems.UISliderHeritage


```lua
(method) UIItems:UISliderHeritage(Label: any, ItemIndex: any, Description: any, Actions: any, Value: any)
```


---

# UIMenu

## AddInstructionButton


```lua
(method) UIMenu:AddInstructionButton(button: any)
```

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## CleanParentSubMenu


```lua
(method) UIMenu:CleanParentSubMenu()
```

PERFORM A CLEAN FOR OPTIMIZATION PURPOSE

## Closable


```lua
boolean
```

## Close


```lua
(method) UIMenu:Close()
  -> void
```

## Closed


```lua
nil
```

## Constructor


```lua
(method) UIMenu:Constructor(Title: string, Subtitle: string, X: number, Y: number, TextureDictionary: string, TextureName: string, R: number, G: number, B: number, A: number)
```

CreateMenu

## Controls


```lua
table
```

## CreateMenu


```lua
function UIMenu.CreateMenu(Title: string, Subtitle: string, X: number, Y: number, TextureDictionary: string, TextureName: string, R: number, G: number, B: number, A: number)
  -> UIMenu
```

CreateMenu

## CreateSubMenu


```lua
function UIMenu.CreateSubMenu(ParentMenu: UIMenu, Title: string, Subtitle: string, X: number, Y: number, TextureDictionary: string, TextureName: string, R: number, G: number, B: number, A: number)
  -> UIMenu
```

CreateSubMenu

## CursorStyle


```lua
integer
```

## Description


```lua
nil
```

## DescriptionHeight


```lua
integer
```

## Display


```lua
table
```

## DisplayGlare


```lua
(method) UIMenu:DisplayGlare(boolean: any)
  -> boolean
```

## DisplayHeader


```lua
(method) UIMenu:DisplayHeader(boolean: any)
  -> boolean
```

## DisplayInstructionalButton


```lua
(method) UIMenu:DisplayInstructionalButton(boolean: any)
  -> boolean
```

## DisplayNavigation


```lua
(method) UIMenu:DisplayNavigation(boolean: any)
  -> boolean
```

## DisplayPageCounter


```lua
(method) UIMenu:DisplayPageCounter(boolean: any)
  -> boolean
```

## DisplaySubtitle


```lua
(method) UIMenu:DisplaySubtitle(boolean: any)
  -> boolean
```

## EditSpriteColor


```lua
(method) UIMenu:EditSpriteColor(R: any, G: any, B: any, A: any)
  -> nil
```

EditSpriteColor

## EnableMouse


```lua
boolean
```

## GetData


```lua
(method) UIMenu:GetData(key: string)
  -> unknown
```

## GetMetatable


```lua
(method) BaseObject:GetMetatable()
  -> table
```

## GetStyleSize


```lua
(method) UIMenu:GetStyleSize()
  -> any
```

GetStyleSize

## GetSubMenus


```lua
(method) UIMenu:GetSubMenus()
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

## Index


```lua
integer
```

## InstructionalButtons


```lua
table
```

## InstructionalScaleform


```lua
unknown
```

## IsClosable


```lua
(method) UIMenu:IsClosable()
  -> boolean
```

## IsInstanceOf


```lua
(method) BaseObject:IsInstanceOf(class_name: string|BaseObject)
  -> boolean
```

## IsOpen


```lua
(method) UIMenu:IsOpen()
  -> boolean
```

## IsShowing


```lua
(method) UIMenu:IsShowing()
  -> boolean|UIMenu
```

## IsVisible


```lua
(method) UIMenu:IsVisible(Items: fun(Items: UIItems), Panels: fun(Panels: UIPanels), onClose: function)
```

## Open


```lua
(method) UIMenu:Open()
```

## Options


```lua
integer
```

## PageCounter


```lua
string
```

## PageCounterColour


```lua
string
```

## Pagination


```lua
table
```

## Parent


```lua
nil
```

## Rectangle


```lua
nil
```

## RefreshIndex


```lua
(method) UIMenu:RefreshIndex()
  -> void
```

RefreshIndex

## RemoveInstructionButton


```lua
(method) UIMenu:RemoveInstructionButton(button: any)
```

## ResetCursorStyle


```lua
(method) UIMenu:ResetCursorStyle()
  -> void
```

ResetCursorStyle

## ResetVisibleItems


```lua
(method) UIMenu:ResetVisibleItems()
```

Reset visibles items

## SafeZoneSize


```lua
nil
```

## Safezone


```lua
boolean
```

## SetClosable


```lua
(method) UIMenu:SetClosable(boolean: any)
```

## SetCursorStyle


```lua
(method) UIMenu:SetCursorStyle(Int: string)
  -> void
```

SetStyleSize

## SetData


```lua
(method) UIMenu:SetData(key: string, value: any)
  -> unknown
```

## SetHasSubMenu


```lua
(method) UIMenu:SetHasSubMenu(parent: UIMenu)
```

## SetPageCounter


```lua
(method) UIMenu:SetPageCounter(Subtitle: string)
  -> nil
```

PageCounter

## SetPosition


```lua
(method) UIMenu:SetPosition(X: number, Y: number)
  -> nil
```

SetPosition

## SetRectangleBanner


```lua
(method) UIMenu:SetRectangleBanner(R: number, G: number, B: number, A: number)
  -> nil
```

SetRectangleBanner

## SetSpriteBanner


```lua
(method) UIMenu:SetSpriteBanner(TextureDictionary: string, Texture: string)
  -> nil
```

SetSpriteBanner

## SetStyleSize


```lua
(method) UIMenu:SetStyleSize(Value: any)
```

## SetSubtitle


```lua
(method) UIMenu:SetSubtitle(Subtitle: string)
  -> nil
```

SetSubtitle

## SetTitle


```lua
(method) UIMenu:SetTitle(Title: string)
  -> nil
```

SetTitle

## SetToString


```lua
(method) BaseObject:SetToString(name: string)
  -> BaseObject
```

## SetTotalItemsPerPage


```lua
(method) UIMenu:SetTotalItemsPerPage(Value: number)
  -> nil
```

SetTotalItemsPerPage

## SetValue


```lua
(method) BaseObject:SetValue(key: string, value: any)
```

## Sprite


```lua
table
```

## Subtitle


```lua
string
```

## SubtitleHeight


```lua
integer
```

## Title


```lua
any
```

## TitleFont


```lua
any
```

## TitleScale


```lua
number
```

## ToString


```lua
(method) BaseObject:ToString()
  -> string
```

## Toggle


```lua
(method) UIMenu:Toggle()
```

## UpdateCursorStyle


```lua
(method) UIMenu:UpdateCursorStyle()
  -> void
```

UpdateCursorStyle

## UpdateInstructionalButtons


```lua
(method) UIMenu:UpdateInstructionalButtons(Visible: any)
```

## WidthOffset


```lua
integer
```

## X


```lua
number
```

## Y


```lua
number
```

## data


```lua
table
```

## emit


```lua
(method) EventEmitter:emit(eventName: string, ...any)
  -> nil
```

## events


```lua
table<string, table<number, fun(...vararg)>>
```

## func


```lua
nil
```

## id


```lua
string
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## on


```lua
(method) EventEmitter:on(eventName: string, callback: fun(...vararg))
  -> table
```

## open


```lua
boolean
```

## panels


```lua
nil
```

## remove


```lua
(method) EventEmitter:remove(eventData: table)
  -> nil
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```


---

# UIMenu


```lua
BaseObject
```


---

# UIMenu.AddInstructionButton


```lua
(method) UIMenu:AddInstructionButton(button: any)
```


---

# UIMenu.CleanParentSubMenu

PERFORM A CLEAN FOR OPTIMIZATION PURPOSE


```lua
(method) UIMenu:CleanParentSubMenu()
```


---

# UIMenu.Closable


```lua
boolean
```


```lua
any
```


---

# UIMenu.Close


```lua
(method) UIMenu:Close()
  -> void
```


---

# UIMenu.Closed


```lua
nil
```


```lua
function
```


---

# UIMenu.Constructor

CreateMenu


```lua
(method) UIMenu:Constructor(Title: string, Subtitle: string, X: number, Y: number, TextureDictionary: string, TextureName: string, R: number, G: number, B: number, A: number)
```


---

# UIMenu.Controls


```lua
table
```


---

# UIMenu.CreateMenu

CreateMenu


```lua
function UIMenu.CreateMenu(Title: string, Subtitle: string, X: number, Y: number, TextureDictionary: string, TextureName: string, R: number, G: number, B: number, A: number)
  -> UIMenu
```


---

# UIMenu.CreateSubMenu

CreateSubMenu


```lua
function UIMenu.CreateSubMenu(ParentMenu: UIMenu, Title: string, Subtitle: string, X: number, Y: number, TextureDictionary: string, TextureName: string, R: number, G: number, B: number, A: number)
  -> UIMenu
```


---

# UIMenu.CursorStyle


```lua
integer
```


```lua
string
```


```lua
integer
```


---

# UIMenu.Description


```lua
nil
```


---

# UIMenu.DescriptionHeight


```lua
integer
```


---

# UIMenu.Display


```lua
table
```


---

# UIMenu.DisplayGlare


```lua
(method) UIMenu:DisplayGlare(boolean: any)
  -> boolean
```


---

# UIMenu.DisplayHeader


```lua
(method) UIMenu:DisplayHeader(boolean: any)
  -> boolean
```


---

# UIMenu.DisplayInstructionalButton


```lua
(method) UIMenu:DisplayInstructionalButton(boolean: any)
  -> boolean
```


---

# UIMenu.DisplayNavigation


```lua
(method) UIMenu:DisplayNavigation(boolean: any)
  -> boolean
```


---

# UIMenu.DisplayPageCounter


```lua
(method) UIMenu:DisplayPageCounter(boolean: any)
  -> boolean
```


---

# UIMenu.DisplaySubtitle


```lua
(method) UIMenu:DisplaySubtitle(boolean: any)
  -> boolean
```


---

# UIMenu.EditSpriteColor

EditSpriteColor


```lua
(method) UIMenu:EditSpriteColor(R: any, G: any, B: any, A: any)
  -> nil
```


---

# UIMenu.EnableMouse


```lua
boolean
```


---

# UIMenu.GetData


```lua
(method) UIMenu:GetData(key: string)
  -> unknown
```


---

# UIMenu.GetStyleSize

GetStyleSize


```lua
(method) UIMenu:GetStyleSize()
  -> any
```


---

# UIMenu.GetSubMenus


```lua
(method) UIMenu:GetSubMenus()
```


---

# UIMenu.Index


```lua
integer
```


```lua
integer
```


```lua
integer
```


---

# UIMenu.InstructionalButtons


```lua
table
```


---

# UIMenu.InstructionalScaleform


```lua
unknown
```


```lua
unknown
```


---

# UIMenu.IsClosable


```lua
(method) UIMenu:IsClosable()
  -> boolean
```


---

# UIMenu.IsOpen


```lua
(method) UIMenu:IsOpen()
  -> boolean
```


---

# UIMenu.IsShowing


```lua
(method) UIMenu:IsShowing()
  -> boolean|UIMenu
```


---

# UIMenu.IsVisible


```lua
(method) UIMenu:IsVisible(Items: fun(Items: UIItems), Panels: fun(Panels: UIPanels), onClose: function)
```


---

# UIMenu.Open


```lua
(method) UIMenu:Open()
```


---

# UIMenu.Options


```lua
integer
```


---

# UIMenu.PageCounter


```lua
string
```


---

# UIMenu.PageCounterColour


```lua
string
```


```lua
string
```


---

# UIMenu.Pagination


```lua
table
```


---

# UIMenu.Parent


```lua
nil
```


```lua
UIMenu
```


```lua
nil
```


---

# UIMenu.Rectangle


```lua
nil
```


```lua
table
```


```lua
nil
```


---

# UIMenu.RefreshIndex

RefreshIndex


```lua
(method) UIMenu:RefreshIndex()
  -> void
```


---

# UIMenu.RemoveInstructionButton


```lua
(method) UIMenu:RemoveInstructionButton(button: any)
```


---

# UIMenu.ResetCursorStyle

ResetCursorStyle


```lua
(method) UIMenu:ResetCursorStyle()
  -> void
```


---

# UIMenu.ResetVisibleItems

Reset visibles items


```lua
(method) UIMenu:ResetVisibleItems()
```


---

# UIMenu.SafeZoneSize


```lua
nil
```


---

# UIMenu.Safezone


```lua
boolean
```


---

# UIMenu.SetClosable


```lua
(method) UIMenu:SetClosable(boolean: any)
```


---

# UIMenu.SetCursorStyle

SetStyleSize


```lua
(method) UIMenu:SetCursorStyle(Int: string)
  -> void
```


---

# UIMenu.SetData


```lua
(method) UIMenu:SetData(key: string, value: any)
  -> unknown
```


---

# UIMenu.SetHasSubMenu


```lua
(method) UIMenu:SetHasSubMenu(parent: UIMenu)
```


---

# UIMenu.SetPageCounter

PageCounter


```lua
(method) UIMenu:SetPageCounter(Subtitle: string)
  -> nil
```


---

# UIMenu.SetPosition

SetPosition


```lua
(method) UIMenu:SetPosition(X: number, Y: number)
  -> nil
```


---

# UIMenu.SetRectangleBanner

SetRectangleBanner


```lua
(method) UIMenu:SetRectangleBanner(R: number, G: number, B: number, A: number)
  -> nil
```


---

# UIMenu.SetSpriteBanner

SetSpriteBanner


```lua
(method) UIMenu:SetSpriteBanner(TextureDictionary: string, Texture: string)
  -> nil
```


---

# UIMenu.SetStyleSize


```lua
(method) UIMenu:SetStyleSize(Value: any)
```


---

# UIMenu.SetSubtitle

SetSubtitle


```lua
(method) UIMenu:SetSubtitle(Subtitle: string)
  -> nil
```


---

# UIMenu.SetTitle

SetTitle


```lua
(method) UIMenu:SetTitle(Title: string)
  -> nil
```


---

# UIMenu.SetTotalItemsPerPage

SetTotalItemsPerPage


```lua
(method) UIMenu:SetTotalItemsPerPage(Value: number)
  -> nil
```


---

# UIMenu.Sprite


```lua
table
```


```lua
nil
```


```lua
table
```


---

# UIMenu.Subtitle


```lua
string
```


```lua
string
```


---

# UIMenu.SubtitleHeight


```lua
integer
```


```lua
unknown
```


```lua
integer
```


```lua
unknown
```


```lua
integer
```


---

# UIMenu.Title


```lua
any
```


```lua
string
```


---

# UIMenu.TitleFont


```lua
any
```


---

# UIMenu.TitleScale


```lua
number
```


---

# UIMenu.Toggle


```lua
(method) UIMenu:Toggle()
```


---

# UIMenu.UpdateCursorStyle

UpdateCursorStyle


```lua
(method) UIMenu:UpdateCursorStyle()
  -> void
```


---

# UIMenu.UpdateInstructionalButtons


```lua
(method) UIMenu:UpdateInstructionalButtons(Visible: any)
```


---

# UIMenu.WidthOffset


```lua
integer
```


```lua
any
```


---

# UIMenu.X


```lua
number
```


```lua
number
```


---

# UIMenu.Y


```lua
number
```


```lua
number
```


---

# UIMenu.data


```lua
table
```


---

# UIMenu.func


```lua
nil
```


```lua
fun(Items: UIItems)
```


---

# UIMenu.id


```lua
string
```


---

# UIMenu.open


```lua
boolean
```


---

# UIMenu.panels


```lua
nil
```


```lua
fun(Panels: UIPanels)
```


---

# UIPanels


```lua
BaseObject
```


---

# UIPanels

## ButtonPanel


```lua
(method) UIPanels:ButtonPanel(LeftText: string, RightText: string, Index: any)
```

BoutonPanel

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## ColorPanel


```lua
(method) UIPanels:ColorPanel(Title: string, Colours: thread, MinimumIndex: number, CurrentIndex: number, Action: any, Index: any, Style: any)
  -> nil
```

ColourPanel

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

## Grid


```lua
(method) UIPanels:Grid(StartedX: any, StartedY: any, TopText: any, BottomText: any, LeftText: any, RightText: any, Action: any, Index: any)
```

## GridHorizontal


```lua
(method) UIPanels:GridHorizontal(StartedX: any, LeftText: any, RightText: any, Action: any, Index: any)
```

## GridVertical


```lua
(method) UIPanels:GridVertical(StartedY: any, TopText: any, BottomText: any, Action: any, Index: any)
```

## IsInstanceOf


```lua
(method) BaseObject:IsInstanceOf(class_name: string|BaseObject)
  -> boolean
```

## PercentagePanel


```lua
(method) UIPanels:PercentagePanel(Percent: number, HeaderText: string, MinText: string, MaxText: string, Action: any, Index: number)
  -> nil
```

PercentagePanel

## RenderSprite


```lua
(method) UIPanels:RenderSprite(Dictionary: any, Texture: any)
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

## StatisticPanel


```lua
(method) UIPanels:StatisticPanel(Percent: any, Text: any, Index: any)
```

## StatisticPanelAdvanced


```lua
(method) UIPanels:StatisticPanelAdvanced(Text: any, Percent: any, RGBA1: any, Percent2: any, RGBA2: any, RGBA3: any, Index: any)
```

## ToString


```lua
(method) BaseObject:ToString()
  -> string
```

## info


```lua
(method) UIPanels:info(Title: string, LeftText: table, RightText: table, Index: number, startAt: number)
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


---

# UIPanels.ButtonPanel

BoutonPanel


```lua
(method) UIPanels:ButtonPanel(LeftText: string, RightText: string, Index: any)
```


---

# UIPanels.ColorPanel

ColourPanel


```lua
(method) UIPanels:ColorPanel(Title: string, Colours: thread, MinimumIndex: number, CurrentIndex: number, Action: any, Index: any, Style: any)
  -> nil
```


---

# UIPanels.Grid


```lua
(method) UIPanels:Grid(StartedX: any, StartedY: any, TopText: any, BottomText: any, LeftText: any, RightText: any, Action: any, Index: any)
```


---

# UIPanels.GridHorizontal


```lua
(method) UIPanels:GridHorizontal(StartedX: any, LeftText: any, RightText: any, Action: any, Index: any)
```


---

# UIPanels.GridVertical


```lua
(method) UIPanels:GridVertical(StartedY: any, TopText: any, BottomText: any, Action: any, Index: any)
```


---

# UIPanels.PercentagePanel

PercentagePanel


```lua
(method) UIPanels:PercentagePanel(Percent: number, HeaderText: string, MinText: string, MaxText: string, Action: any, Index: number)
  -> nil
```


---

# UIPanels.RenderSprite


```lua
(method) UIPanels:RenderSprite(Dictionary: any, Texture: any)
```


---

# UIPanels.StatisticPanel


```lua
(method) UIPanels:StatisticPanel(Percent: any, Text: any, Index: any)
```


---

# UIPanels.StatisticPanelAdvanced


```lua
(method) UIPanels:StatisticPanelAdvanced(Text: any, Percent: any, RGBA1: any, Percent2: any, RGBA2: any, RGBA3: any, Index: any)
```


---

# UIPanels.info


```lua
(method) UIPanels:info(Title: string, LeftText: table, RightText: table, Index: number, startAt: number)
```


---

# UISize


---

# Visual

## FloatingHelpText


```lua
function Visual.FloatingHelpText(text: any, sound: any, loop: any)
```

## Prompt


```lua
function Visual.Prompt(text: any, spinner: any)
```

## PromptDuration


```lua
function Visual.PromptDuration(duration: any, text: any, spinner: any)
```

## ResetPrompt


```lua
function Visual.ResetPrompt()
```

## Subtitle


```lua
function Visual.Subtitle(text: any, time: any)
```


---

# Window

## Heritage


```lua
table
```


---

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

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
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

## SetToString


```lua
(method) BaseObject:SetToString(name: string)
  -> BaseObject
```

## SetValue


```lua
(method) BaseObject:SetValue(key: string, value: any)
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

## ToString


```lua
(method) BaseObject:ToString()
  -> string
```

## actions


```lua
List
```

## active


```lua
boolean
```

## emit


```lua
(method) EventEmitter:emit(eventName: string, ...any)
  -> nil
```

## events


```lua
table<string, table<number, fun(...vararg)>>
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

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## on


```lua
(method) EventEmitter:on(eventName: string, callback: fun(...vararg))
  -> table
```

## position


```lua
vector3
```

## radius


```lua
Map
```

## remove


```lua
(method) EventEmitter:remove(eventData: table)
  -> nil
```

## resource


```lua
string
```

## size


```lua
number
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```


---

# ZoneRadius

## AddAction


```lua
(method) ZoneRadius:AddAction(action: fun(self: ZoneRadius))
  -> ZoneRadius
```

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) ZoneRadius:Constructor()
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

## Handle


```lua
(method) ZoneRadius:Handle()
```

 Should not be called directly.

## IsIn


```lua
(method) ZoneRadius:IsIn()
  -> boolean
```

## IsInstanceOf


```lua
(method) BaseObject:IsInstanceOf(class_name: string|BaseObject)
  -> boolean
```

## OnEnter


```lua
(method) ZoneRadius:OnEnter(callback: fun(self: ZoneRadius))
  -> ZoneRadius
```

## OnExit


```lua
(method) ZoneRadius:OnExit(callback: fun(self: ZoneRadius))
  -> ZoneRadius
```

## SetPosition


```lua
(method) ZoneRadius:SetPosition(position: vector3)
  -> ZoneRadius
```

## SetSize


```lua
(method) ZoneRadius:SetSize(size: number)
  -> ZoneRadius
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

## actions


```lua
List
```

## active


```lua
boolean
```

## emit


```lua
(method) EventEmitter:emit(eventName: string, ...any)
  -> nil
```

## events


```lua
table<string, table<number, fun(...vararg)>>
```

## id


```lua
string
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## on


```lua
(method) EventEmitter:on(eventName: string, callback: fun(...vararg))
  -> table
```

## position


```lua
vector3
```

## remove


```lua
(method) EventEmitter:remove(eventData: table)
  -> nil
```

## size


```lua
number
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```


---

# ZoneService

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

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

## resources


```lua
table<string, string[]>
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```

## zones


```lua
table<string, InternalZone>
```


---

# _C


```lua
function _C(lang: string, data: table)
  -> Locale
```


---

# _G


A global variable (not a function) that holds the global environment (see [§2.2](http://www.lua.org/manual/5.4/manual.html#2.2)). Lua itself does not use this variable; changing its value does not affect any environment, nor vice versa.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-_G)



```lua
_G
```


---

# _U


```lua
function _U(str: string, ...any)
  -> string
```


---

# _VERSION


A global variable (not a function) that holds a string containing the running Lua version.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-_VERSION)



```lua
string
```


---

# _print


```lua
function
```


---

# arg


Command-line arguments of Lua Standalone.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-arg)



```lua
string[]
```


---

# assert


Raises an error if the value of its argument v is false (i.e., `nil` or `false`); otherwise, returns all its arguments. In case of error, `message` is the error object; when absent, it defaults to `"assertion failed!"`

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-assert)


```lua
function assert(v?: <T>, message?: any, ...any)
  -> <T>
  2. ...any
```


---

# async


```lua
table
```


---

# async

## wait


```lua
fun(ms: number):void
```


---

# author

 fxmanifest resource metadata

 Resource author


```lua
function author(author: string)
```


---

# client_script

 fxmanifest resource metadata

 Resource client script


```lua
function client_script(client_script: string)
```


---

# client_scripts

 fxmanifest resource metadata

 Resource client scripts list


```lua
function client_scripts(client_scripts: table)
```


---

# collectgarbage


This function is a generic interface to the garbage collector. It performs different functions according to its first argument, `opt`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-collectgarbage)


```lua
opt:
   -> "collect" -- Performs a full garbage-collection cycle.
    | "stop" -- Stops automatic execution.
    | "restart" -- Restarts automatic execution.
    | "count" -- Returns the total memory in Kbytes.
    | "step" -- Performs a garbage-collection step.
    | "isrunning" -- Returns whether the collector is running.
    | "incremental" -- Change the collector mode to incremental.
    | "generational" -- Change the collector mode to generational.
```


```lua
function collectgarbage(opt?: "collect"|"count"|"generational"|"incremental"|"isrunning"...(+3), ...any)
  -> any
```


---

# console

## debug


```lua
function console.debug(...any)
```

## err


```lua
function console.err(...any)
```

## log


```lua
function console.log(...any)
```

## success


```lua
function console.success(...any)
```

## warn


```lua
function console.warn(...any)
```


---

# console


```lua
console
```


---

# console.debug


```lua
function console.debug(...any)
```


---

# console.err


```lua
function console.err(...any)
```


---

# console.log


```lua
function console.log(...any)
```


---

# console.success


```lua
function console.success(...any)
```


---

# console.warn


```lua
function console.warn(...any)
```


---

# coroutine




[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-coroutine)



```lua
coroutinelib
```


---

# coroutine.close


Closes coroutine `co` , closing all its pending to-be-closed variables and putting the coroutine in a dead state.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-coroutine.close)


```lua
function coroutine.close(co: thread)
  -> noerror: boolean
  2. errorobject: any
```


---

# coroutine.create


Creates a new coroutine, with body `f`. `f` must be a function. Returns this new coroutine, an object with type `"thread"`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-coroutine.create)


```lua
function coroutine.create(f: fun(...any):...unknown)
  -> thread
```


---

# coroutine.isyieldable


Returns true when the coroutine `co` can yield. The default for `co` is the running coroutine.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-coroutine.isyieldable)


```lua
function coroutine.isyieldable(co?: thread)
  -> boolean
```


---

# coroutine.resume


Starts or continues the execution of coroutine `co`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-coroutine.resume)


```lua
function coroutine.resume(co: thread, val1?: any, ...any)
  -> success: boolean
  2. ...any
```


---

# coroutine.running


Returns the running coroutine plus a boolean, true when the running coroutine is the main one.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-coroutine.running)


```lua
function coroutine.running()
  -> running: thread
  2. ismain: boolean
```


---

# coroutine.status


Returns the status of coroutine `co`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-coroutine.status)


```lua
return #1:
    | "running" -- Is running.
    | "suspended" -- Is suspended or not started.
    | "normal" -- Is active but not running.
    | "dead" -- Has finished or stopped with an error.
```


```lua
function coroutine.status(co: thread)
  -> "dead"|"normal"|"running"|"suspended"
```


---

# coroutine.wrap


Creates a new coroutine, with body `f`; `f` must be a function. Returns a function that resumes the coroutine each time it is called.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-coroutine.wrap)


```lua
function coroutine.wrap(f: fun(...any):...unknown)
  -> fun(...any):...unknown
```


---

# coroutine.yield


Suspends the execution of the calling coroutine.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-coroutine.yield)


```lua
(async) function coroutine.yield(...any)
  -> ...any
```


---

# debug




[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug)



```lua
debuglib
```


---

# debug.debug


Enters an interactive mode with the user, running each string that the user enters.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.debug)


```lua
function debug.debug()
```


---

# debug.getfenv


Returns the environment of object `o` .

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.getfenv)


```lua
function debug.getfenv(o: any)
  -> table
```


---

# debug.gethook


Returns the current hook settings of the thread.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.gethook)


```lua
function debug.gethook(co?: thread)
  -> hook: function
  2. mask: string
  3. count: integer
```


---

# debug.getinfo


Returns a table with information about a function.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.getinfo)


---

```lua
what:
   +> "n" -- `name` and `namewhat`
   +> "S" -- `source`, `short_src`, `linedefined`, `lastlinedefined`, and `what`
   +> "l" -- `currentline`
   +> "t" -- `istailcall`
   +> "u" -- `nups`, `nparams`, and `isvararg`
   +> "f" -- `func`
   +> "r" -- `ftransfer` and `ntransfer`
   +> "L" -- `activelines`
```


```lua
function debug.getinfo(thread: thread, f: integer|fun(...any):...unknown, what?: string|"L"|"S"|"f"|"l"...(+4))
  -> debuginfo
```


---

# debug.getlocal


Returns the name and the value of the local variable with index `local` of the function at level `f` of the stack.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.getlocal)


```lua
function debug.getlocal(thread: thread, f: integer|fun(...any):...unknown, index: integer)
  -> name: string
  2. value: any
```


---

# debug.getmetatable


Returns the metatable of the given value.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.getmetatable)


```lua
function debug.getmetatable(object: any)
  -> metatable: table
```


---

# debug.getregistry


Returns the registry table.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.getregistry)


```lua
function debug.getregistry()
  -> table
```


---

# debug.getupvalue


Returns the name and the value of the upvalue with index `up` of the function.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.getupvalue)


```lua
function debug.getupvalue(f: fun(...any):...unknown, up: integer)
  -> name: string
  2. value: any
```


---

# debug.getuservalue


Returns the `n`-th user value associated
to the userdata `u` plus a boolean,
`false` if the userdata does not have that value.


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.getuservalue)


```lua
function debug.getuservalue(u: userdata, n?: integer)
  -> any
  2. boolean
```


---

# debug.setcstacklimit


### **Deprecated in `Lua 5.4.2`**

Sets a new limit for the C stack. This limit controls how deeply nested calls can go in Lua, with the intent of avoiding a stack overflow.

In case of success, this function returns the old limit. In case of error, it returns `false`.


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.setcstacklimit)


```lua
function debug.setcstacklimit(limit: integer)
  -> boolean|integer
```


---

# debug.setfenv


Sets the environment of the given `object` to the given `table` .

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.setfenv)


```lua
function debug.setfenv(object: <T>, env: table)
  -> object: <T>
```


---

# debug.sethook


Sets the given function as a hook.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.sethook)


---

```lua
mask:
   +> "c" -- Calls hook when Lua calls a function.
   +> "r" -- Calls hook when Lua returns from a function.
   +> "l" -- Calls hook when Lua enters a new line of code.
```


```lua
function debug.sethook(thread: thread, hook: fun(...any):...unknown, mask: string|"c"|"l"|"r", count?: integer)
```


---

# debug.setlocal


Assigns the `value` to the local variable with index `local` of the function at `level` of the stack.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.setlocal)


```lua
function debug.setlocal(thread: thread, level: integer, index: integer, value: any)
  -> name: string
```


---

# debug.setmetatable


Sets the metatable for the given value to the given table (which can be `nil`).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.setmetatable)


```lua
function debug.setmetatable(value: <T>, meta?: table)
  -> value: <T>
```


---

# debug.setupvalue


Assigns the `value` to the upvalue with index `up` of the function.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.setupvalue)


```lua
function debug.setupvalue(f: fun(...any):...unknown, up: integer, value: any)
  -> name: string
```


---

# debug.setuservalue


Sets the given `value` as
the `n`-th user value associated to the given `udata`.
`udata` must be a full userdata.


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.setuservalue)


```lua
function debug.setuservalue(udata: userdata, value: any, n?: integer)
  -> udata: userdata
```


---

# debug.traceback


Returns a string with a traceback of the call stack. The optional message string is appended at the beginning of the traceback.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.traceback)


```lua
function debug.traceback(thread: thread, message?: any, level?: integer)
  -> message: string
```


---

# debug.upvalueid


Returns a unique identifier (as a light userdata) for the upvalue numbered `n` from the given function.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.upvalueid)


```lua
function debug.upvalueid(f: fun(...any):...unknown, n: integer)
  -> id: lightuserdata
```


---

# debug.upvaluejoin


Make the `n1`-th upvalue of the Lua closure `f1` refer to the `n2`-th upvalue of the Lua closure `f2`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-debug.upvaluejoin)


```lua
function debug.upvaluejoin(f1: fun(...any):...unknown, n1: integer, f2: fun(...any):...unknown, n2: integer)
```


---

# deferrals

## defer


```lua
fun():void
```

## done


```lua
fun(failureReason: string):void
```

## presentCard


```lua
fun(card: table, cb: fun(data: table, rawData: string):void):void
```

## update


```lua
fun(message: string):void
```


---

# dependencies

 fxmanifest resource metadata

 Resource dependency list


```lua
function dependencies(dependencies: table)
```


---

# dependency

 fxmanifest resource metadata

 Resource dependency


```lua
function dependency(dependency: string)
```


---

# description

 fxmanifest resource metadata

 Resource descriptor


```lua
function description(description: string)
```


---

# dofile


Opens the named file and executes its content as a Lua chunk. When called without arguments, `dofile` executes the content of the standard input (`stdin`). Returns all values returned by the chunk. In case of errors, `dofile` propagates the error to its caller. (That is, `dofile` does not run in protected mode.)

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-dofile)


```lua
function dofile(filename?: string)
  -> ...any
```


---

# eCitizenFXEvents

```lua
{
    onResourceStart: string = onResourceStart,
    onResourceStop: string = onResourceStop,
    playerConnecting: string = playerConnecting,
    entityCreating: string = entityCreating,
    entityCreated: string = entityCreated,
}
```


---

# eCitizenFXEvents


```lua
table
```


---

# eCitizenFXEvents.entityCreated


---

# eCitizenFXEvents.entityCreating


---

# eCitizenFXEvents.onResourceStart


---

# eCitizenFXEvents.onResourceStop


---

# eCitizenFXEvents.playerConnecting


---

# eDiscordColor

```lua
{
    Default: integer = 14423100,
    Blue: integer = 255,
    Red: integer = 16711680,
    Green: integer = 65280,
    White: integer = 16777215,
    Black: integer = 0,
    Orange: integer = 16744192,
    Yellow: integer = 16776960,
    Pink: integer = 16761035,
    LightGreen: integer = 65309,
}
```


---

# eDiscordColor

 https://www.spycolor.com/


```lua
table
```


---

# eDiscordColor.Black


---

# eDiscordColor.Blue


---

# eDiscordColor.Default


---

# eDiscordColor.Green


---

# eDiscordColor.LightGreen


---

# eDiscordColor.Orange


---

# eDiscordColor.Pink


---

# eDiscordColor.Red


---

# eDiscordColor.White


---

# eDiscordColor.Yellow


---

# eEntityEvents

```lua
{
    UpdatedCoords: string = update_coords,
}
```


---

# eEntityEvents


```lua
table
```


---

# eEntityEvents.UpdatedCoords


---

# eHUDColorIndex


```lua
table
```


---

# eHUDColorIndex

```lua
{
    PURE_WHITE: integer = 0,
    WHITE: integer = 1,
    BLACK: integer = 2,
    GREY: integer = 3,
    GREYLIGHT: integer = 4,
    GREYDARK: integer = 5,
    RED: integer = 6,
    REDLIGHT: integer = 7,
    REDDARK: integer = 8,
    BLUE: integer = 9,
    BLUELIGHT: integer = 10,
    BLUEDARK: integer = 11,
    YELLOW: integer = 12,
    YELLOWLIGHT: integer = 13,
    YELLOWDARK: integer = 14,
    ORANGE: integer = 15,
    ORANGELIGHT: integer = 16,
    ORANGEDARK: integer = 17,
    GREEN: integer = 18,
    GREENLIGHT: integer = 19,
    GREENDARK: integer = 20,
    PURPLE: integer = 21,
    PURPLELIGHT: integer = 22,
    PURPLEDARK: integer = 23,
    PINK: integer = 24,
    RADAR_HEALTH: integer = 25,
    RADAR_ARMOUR: integer = 26,
    RADAR_DAMAGE: integer = 27,
    NET_PLAYER1: integer = 28,
    NET_PLAYER2: integer = 29,
    NET_PLAYER3: integer = 30,
    NET_PLAYER4: integer = 31,
    NET_PLAYER5: integer = 32,
    NET_PLAYER6: integer = 33,
    NET_PLAYER7: integer = 34,
    NET_PLAYER8: integer = 35,
    NET_PLAYER9: integer = 36,
    NET_PLAYER10: integer = 37,
    NET_PLAYER11: integer = 38,
    NET_PLAYER12: integer = 39,
    NET_PLAYER13: integer = 40,
    NET_PLAYER14: integer = 41,
    NET_PLAYER15: integer = 42,
    NET_PLAYER16: integer = 43,
    NET_PLAYER17: integer = 44,
    NET_PLAYER18: integer = 45,
    NET_PLAYER19: integer = 46,
    NET_PLAYER20: integer = 47,
    NET_PLAYER21: integer = 48,
    NET_PLAYER22: integer = 49,
    NET_PLAYER23: integer = 50,
    NET_PLAYER24: integer = 51,
    NET_PLAYER25: integer = 52,
    NET_PLAYER26: integer = 53,
    NET_PLAYER27: integer = 54,
    NET_PLAYER28: integer = 55,
    NET_PLAYER29: integer = 56,
    NET_PLAYER30: integer = 57,
    NET_PLAYER31: integer = 58,
    NET_PLAYER32: integer = 59,
    SIMPLEBLIP_DEFAULT: integer = 60,
    MENU_BLUE: integer = 61,
    MENU_GREY_LIGHT: integer = 62,
    MENU_BLUE_EXTRA_DARK: integer = 63,
    MENU_YELLOW: integer = 64,
    MENU_YELLOW_DARK: integer = 65,
    MENU_GREEN: integer = 66,
    MENU_GREY: integer = 67,
    MENU_GREY_DARK: integer = 68,
    MENU_HIGHLIGHT: integer = 69,
    MENU_STANDARD: integer = 70,
    MENU_DIMMED: integer = 71,
    MENU_EXTRA_DIMMED: integer = 72,
    BRIEF_TITLE: integer = 73,
    MID_GREY_MP: integer = 74,
    NET_PLAYER1_DARK: integer = 75,
    NET_PLAYER2_DARK: integer = 76,
    NET_PLAYER3_DARK: integer = 77,
    NET_PLAYER4_DARK: integer = 78,
    NET_PLAYER5_DARK: integer = 79,
    NET_PLAYER6_DARK: integer = 80,
    NET_PLAYER7_DARK: integer = 81,
    NET_PLAYER8_DARK: integer = 82,
    NET_PLAYER9_DARK: integer = 83,
    NET_PLAYER10_DARK: integer = 84,
    NET_PLAYER11_DARK: integer = 85,
    NET_PLAYER12_DARK: integer = 86,
    NET_PLAYER13_DARK: integer = 87,
    NET_PLAYER14_DARK: integer = 88,
    NET_PLAYER15_DARK: integer = 89,
    NET_PLAYER16_DARK: integer = 90,
    NET_PLAYER17_DARK: integer = 91,
    NET_PLAYER18_DARK: integer = 92,
    NET_PLAYER19_DARK: integer = 93,
    NET_PLAYER20_DARK: integer = 94,
    NET_PLAYER21_DARK: integer = 95,
    NET_PLAYER22_DARK: integer = 96,
    NET_PLAYER23_DARK: integer = 97,
    NET_PLAYER24_DARK: integer = 98,
    NET_PLAYER25_DARK: integer = 99,
    NET_PLAYER26_DARK: integer = 100,
    NET_PLAYER27_DARK: integer = 101,
    NET_PLAYER28_DARK: integer = 102,
    NET_PLAYER29_DARK: integer = 103,
    NET_PLAYER30_DARK: integer = 104,
    NET_PLAYER31_DARK: integer = 105,
    NET_PLAYER32_DARK: integer = 106,
    BRONZE: integer = 107,
    SILVER: integer = 108,
    GOLD: integer = 109,
    PLATINUM: integer = 110,
    GANG1: integer = 111,
    GANG2: integer = 112,
    GANG3: integer = 113,
    GANG4: integer = 114,
    SAME_CREW: integer = 115,
    FREEMODE: integer = 116,
    PAUSE_BG: integer = 117,
    FRIENDLY: integer = 118,
    ENEMY: integer = 119,
    LOCATION: integer = 120,
    PICKUP: integer = 121,
    PAUSE_SINGLEPLAYER: integer = 122,
    FREEMODE_DARK: integer = 123,
    INACTIVE_MISSION: integer = 124,
    DAMAGE: integer = 125,
    PINKLIGHT: integer = 126,
    PM_MITEM_HIGHLIGHT: integer = 127,
    SCRIPT_VARIABLE: integer = 128,
    YOGA: integer = 129,
    TENNIS: integer = 130,
    GOLF: integer = 131,
    SHOOTING_RANGE: integer = 132,
    FLIGHT_SCHOOL: integer = 133,
    NORTH_BLUE: integer = 134,
    SOCIAL_CLUB: integer = 135,
    PLATFORM_BLUE: integer = 136,
    PLATFORM_GREEN: integer = 137,
    PLATFORM_GREY: integer = 138,
    FACEBOOK_BLUE: integer = 139,
    INGAME_BG: integer = 140,
    DARTS: integer = 141,
    WAYPOINT: integer = 142,
    MICHAEL: integer = 143,
    FRANKLIN: integer = 144,
    TREVOR: integer = 145,
    GOLF_P1: integer = 146,
    GOLF_P2: integer = 147,
    GOLF_P3: integer = 148,
    GOLF_P4: integer = 149,
    WAYPOINTLIGHT: integer = 150,
    WAYPOINTDARK: integer = 151,
    PANEL_LIGHT: integer = 152,
    MICHAEL_DARK: integer = 153,
    FRANKLIN_DARK: integer = 154,
    TREVOR_DARK: integer = 155,
    OBJECTIVE_ROUTE: integer = 156,
    PAUSEMAP_TINT: integer = 157,
    PAUSE_DESELECT: integer = 158,
    PM_WEAPONS_PURCHASABLE: integer = 159,
    PM_WEAPONS_LOCKED: integer = 160,
    END_SCREEN_BG: integer = 161,
    CHOP: integer = 162,
    PAUSEMAP_TINT_HALF: integer = 163,
    NORTH_BLUE_OFFICIAL: integer = 164,
    SCRIPT_VARIABLE_2: integer = 165,
    H: integer = 166,
    HDARK: integer = 167,
    T: integer = 168,
    TDARK: integer = 169,
    HSHARD: integer = 170,
    CONTROLLER_MICHAEL: integer = 171,
    CONTROLLER_FRANKLIN: integer = 172,
    CONTROLLER_TREVOR: integer = 173,
    CONTROLLER_CHOP: integer = 174,
    VIDEO_EDITOR_VIDEO: integer = 175,
    VIDEO_EDITOR_AUDIO: integer = 176,
    VIDEO_EDITOR_TEXT: integer = 177,
    HB_BLUE: integer = 178,
    HB_YELLOW: integer = 179,
    VIDEO_EDITOR_SCORE: integer = 180,
    VIDEO_EDITOR_AUDIO_FADEOUT: integer = 181,
    VIDEO_EDITOR_TEXT_FADEOUT: integer = 182,
    VIDEO_EDITOR_SCORE_FADEOUT: integer = 183,
    HEIST_BACKGROUND: integer = 184,
    VIDEO_EDITOR_AMBIENT: integer = 185,
    VIDEO_EDITOR_AMBIENT_FADEOUT: integer = 186,
    VIDEO_EDITOR_AMBIENT_DARK: integer = 187,
    VIDEO_EDITOR_AMBIENT_LIGHT: integer = 188,
    VIDEO_EDITOR_AMBIENT_MID: integer = 189,
    LOW_FLOW: integer = 190,
    LOW_FLOW_DARK: integer = 191,
    G1: integer = 192,
    G2: integer = 193,
    G3: integer = 194,
    G4: integer = 195,
    G5: integer = 196,
    G6: integer = 197,
    G7: integer = 198,
    G8: integer = 199,
    G9: integer = 200,
    G10: integer = 201,
    G11: integer = 202,
    G12: integer = 203,
    G13: integer = 204,
    G14: integer = 205,
    G15: integer = 206,
    ADVERSARY: integer = 207,
    DEGEN_RED: integer = 208,
    DEGEN_YELLOW: integer = 209,
    DEGEN_GREEN: integer = 210,
    DEGEN_CYAN: integer = 211,
    DEGEN_BLUE: integer = 212,
    DEGEN_MAGENTA: integer = 213,
    STUNT_1: integer = 214,
    STUNT_2: integer = 215,
    SPECIAL_RACE_SERIES: integer = 216,
    SPECIAL_RACE_SERIES_DARK: integer = 217,
    CS: integer = 218,
    CS_DARK: integer = 219,
    TECH_GREEN: integer = 220,
    TECH_GREEN_DARK: integer = 221,
    TECH_RED: integer = 222,
    TECH_GREEN_VERY_DARK: integer = 223,
    PLACEHOLDER_01: integer = 224,
    PLACEHOLDER_02: integer = 225,
    PLACEHOLDER_03: integer = 226,
    PLACEHOLDER_04: integer = 227,
    PLACEHOLDER_05: integer = 228,
    PLACEHOLDER_06: integer = 229,
    PLACEHOLDER_07: integer = 230,
    PLACEHOLDER_08: integer = 231,
    PLACEHOLDER_09: integer = 232,
    PLACEHOLDER_10: integer = 233,
}
```


---

# eHUDColorIndex.ADVERSARY


---

# eHUDColorIndex.BLACK


---

# eHUDColorIndex.BLUE


---

# eHUDColorIndex.BLUEDARK


---

# eHUDColorIndex.BLUELIGHT


---

# eHUDColorIndex.BRIEF_TITLE


---

# eHUDColorIndex.BRONZE


---

# eHUDColorIndex.CHOP


---

# eHUDColorIndex.CONTROLLER_CHOP


---

# eHUDColorIndex.CONTROLLER_FRANKLIN


---

# eHUDColorIndex.CONTROLLER_MICHAEL


---

# eHUDColorIndex.CONTROLLER_TREVOR


---

# eHUDColorIndex.CS


---

# eHUDColorIndex.CS_DARK


---

# eHUDColorIndex.DAMAGE


---

# eHUDColorIndex.DARTS


---

# eHUDColorIndex.DEGEN_BLUE


---

# eHUDColorIndex.DEGEN_CYAN


---

# eHUDColorIndex.DEGEN_GREEN


---

# eHUDColorIndex.DEGEN_MAGENTA


---

# eHUDColorIndex.DEGEN_RED


---

# eHUDColorIndex.DEGEN_YELLOW


---

# eHUDColorIndex.END_SCREEN_BG


---

# eHUDColorIndex.ENEMY


---

# eHUDColorIndex.FACEBOOK_BLUE


---

# eHUDColorIndex.FLIGHT_SCHOOL


---

# eHUDColorIndex.FRANKLIN


---

# eHUDColorIndex.FRANKLIN_DARK


---

# eHUDColorIndex.FREEMODE


---

# eHUDColorIndex.FREEMODE_DARK


---

# eHUDColorIndex.FRIENDLY


---

# eHUDColorIndex.G1


---

# eHUDColorIndex.G10


---

# eHUDColorIndex.G11


---

# eHUDColorIndex.G12


---

# eHUDColorIndex.G13


---

# eHUDColorIndex.G14


---

# eHUDColorIndex.G15


---

# eHUDColorIndex.G2


---

# eHUDColorIndex.G3


---

# eHUDColorIndex.G4


---

# eHUDColorIndex.G5


---

# eHUDColorIndex.G6


---

# eHUDColorIndex.G7


---

# eHUDColorIndex.G8


---

# eHUDColorIndex.G9


---

# eHUDColorIndex.GANG1


---

# eHUDColorIndex.GANG2


---

# eHUDColorIndex.GANG3


---

# eHUDColorIndex.GANG4


---

# eHUDColorIndex.GOLD


---

# eHUDColorIndex.GOLF


---

# eHUDColorIndex.GOLF_P1


---

# eHUDColorIndex.GOLF_P2


---

# eHUDColorIndex.GOLF_P3


---

# eHUDColorIndex.GOLF_P4


---

# eHUDColorIndex.GREEN


---

# eHUDColorIndex.GREENDARK


---

# eHUDColorIndex.GREENLIGHT


---

# eHUDColorIndex.GREY


---

# eHUDColorIndex.GREYDARK


---

# eHUDColorIndex.GREYLIGHT


---

# eHUDColorIndex.H


---

# eHUDColorIndex.HB_BLUE


---

# eHUDColorIndex.HB_YELLOW


---

# eHUDColorIndex.HDARK


---

# eHUDColorIndex.HEIST_BACKGROUND


---

# eHUDColorIndex.HSHARD


---

# eHUDColorIndex.INACTIVE_MISSION


---

# eHUDColorIndex.INGAME_BG


---

# eHUDColorIndex.LOCATION


---

# eHUDColorIndex.LOW_FLOW


---

# eHUDColorIndex.LOW_FLOW_DARK


---

# eHUDColorIndex.MENU_BLUE


---

# eHUDColorIndex.MENU_BLUE_EXTRA_DARK


---

# eHUDColorIndex.MENU_DIMMED


---

# eHUDColorIndex.MENU_EXTRA_DIMMED


---

# eHUDColorIndex.MENU_GREEN


---

# eHUDColorIndex.MENU_GREY


---

# eHUDColorIndex.MENU_GREY_DARK


---

# eHUDColorIndex.MENU_GREY_LIGHT


---

# eHUDColorIndex.MENU_HIGHLIGHT


---

# eHUDColorIndex.MENU_STANDARD


---

# eHUDColorIndex.MENU_YELLOW


---

# eHUDColorIndex.MENU_YELLOW_DARK


---

# eHUDColorIndex.MICHAEL


---

# eHUDColorIndex.MICHAEL_DARK


---

# eHUDColorIndex.MID_GREY_MP


---

# eHUDColorIndex.NET_PLAYER1


---

# eHUDColorIndex.NET_PLAYER10


---

# eHUDColorIndex.NET_PLAYER10_DARK


---

# eHUDColorIndex.NET_PLAYER11


---

# eHUDColorIndex.NET_PLAYER11_DARK


---

# eHUDColorIndex.NET_PLAYER12


---

# eHUDColorIndex.NET_PLAYER12_DARK


---

# eHUDColorIndex.NET_PLAYER13


---

# eHUDColorIndex.NET_PLAYER13_DARK


---

# eHUDColorIndex.NET_PLAYER14


---

# eHUDColorIndex.NET_PLAYER14_DARK


---

# eHUDColorIndex.NET_PLAYER15


---

# eHUDColorIndex.NET_PLAYER15_DARK


---

# eHUDColorIndex.NET_PLAYER16


---

# eHUDColorIndex.NET_PLAYER16_DARK


---

# eHUDColorIndex.NET_PLAYER17


---

# eHUDColorIndex.NET_PLAYER17_DARK


---

# eHUDColorIndex.NET_PLAYER18


---

# eHUDColorIndex.NET_PLAYER18_DARK


---

# eHUDColorIndex.NET_PLAYER19


---

# eHUDColorIndex.NET_PLAYER19_DARK


---

# eHUDColorIndex.NET_PLAYER1_DARK


---

# eHUDColorIndex.NET_PLAYER2


---

# eHUDColorIndex.NET_PLAYER20


---

# eHUDColorIndex.NET_PLAYER20_DARK


---

# eHUDColorIndex.NET_PLAYER21


---

# eHUDColorIndex.NET_PLAYER21_DARK


---

# eHUDColorIndex.NET_PLAYER22


---

# eHUDColorIndex.NET_PLAYER22_DARK


---

# eHUDColorIndex.NET_PLAYER23


---

# eHUDColorIndex.NET_PLAYER23_DARK


---

# eHUDColorIndex.NET_PLAYER24


---

# eHUDColorIndex.NET_PLAYER24_DARK


---

# eHUDColorIndex.NET_PLAYER25


---

# eHUDColorIndex.NET_PLAYER25_DARK


---

# eHUDColorIndex.NET_PLAYER26


---

# eHUDColorIndex.NET_PLAYER26_DARK


---

# eHUDColorIndex.NET_PLAYER27


---

# eHUDColorIndex.NET_PLAYER27_DARK


---

# eHUDColorIndex.NET_PLAYER28


---

# eHUDColorIndex.NET_PLAYER28_DARK


---

# eHUDColorIndex.NET_PLAYER29


---

# eHUDColorIndex.NET_PLAYER29_DARK


---

# eHUDColorIndex.NET_PLAYER2_DARK


---

# eHUDColorIndex.NET_PLAYER3


---

# eHUDColorIndex.NET_PLAYER30


---

# eHUDColorIndex.NET_PLAYER30_DARK


---

# eHUDColorIndex.NET_PLAYER31


---

# eHUDColorIndex.NET_PLAYER31_DARK


---

# eHUDColorIndex.NET_PLAYER32


---

# eHUDColorIndex.NET_PLAYER32_DARK


---

# eHUDColorIndex.NET_PLAYER3_DARK


---

# eHUDColorIndex.NET_PLAYER4


---

# eHUDColorIndex.NET_PLAYER4_DARK


---

# eHUDColorIndex.NET_PLAYER5


---

# eHUDColorIndex.NET_PLAYER5_DARK


---

# eHUDColorIndex.NET_PLAYER6


---

# eHUDColorIndex.NET_PLAYER6_DARK


---

# eHUDColorIndex.NET_PLAYER7


---

# eHUDColorIndex.NET_PLAYER7_DARK


---

# eHUDColorIndex.NET_PLAYER8


---

# eHUDColorIndex.NET_PLAYER8_DARK


---

# eHUDColorIndex.NET_PLAYER9


---

# eHUDColorIndex.NET_PLAYER9_DARK


---

# eHUDColorIndex.NORTH_BLUE


---

# eHUDColorIndex.NORTH_BLUE_OFFICIAL


---

# eHUDColorIndex.OBJECTIVE_ROUTE


---

# eHUDColorIndex.ORANGE


---

# eHUDColorIndex.ORANGEDARK


---

# eHUDColorIndex.ORANGELIGHT


---

# eHUDColorIndex.PANEL_LIGHT


---

# eHUDColorIndex.PAUSEMAP_TINT


---

# eHUDColorIndex.PAUSEMAP_TINT_HALF


---

# eHUDColorIndex.PAUSE_BG


---

# eHUDColorIndex.PAUSE_DESELECT


---

# eHUDColorIndex.PAUSE_SINGLEPLAYER


---

# eHUDColorIndex.PICKUP


---

# eHUDColorIndex.PINK


---

# eHUDColorIndex.PINKLIGHT


---

# eHUDColorIndex.PLACEHOLDER_01


---

# eHUDColorIndex.PLACEHOLDER_02


---

# eHUDColorIndex.PLACEHOLDER_03


---

# eHUDColorIndex.PLACEHOLDER_04


---

# eHUDColorIndex.PLACEHOLDER_05


---

# eHUDColorIndex.PLACEHOLDER_06


---

# eHUDColorIndex.PLACEHOLDER_07


---

# eHUDColorIndex.PLACEHOLDER_08


---

# eHUDColorIndex.PLACEHOLDER_09


---

# eHUDColorIndex.PLACEHOLDER_10


---

# eHUDColorIndex.PLATFORM_BLUE


---

# eHUDColorIndex.PLATFORM_GREEN


---

# eHUDColorIndex.PLATFORM_GREY


---

# eHUDColorIndex.PLATINUM


---

# eHUDColorIndex.PM_MITEM_HIGHLIGHT


---

# eHUDColorIndex.PM_WEAPONS_LOCKED


---

# eHUDColorIndex.PM_WEAPONS_PURCHASABLE


---

# eHUDColorIndex.PURE_WHITE


---

# eHUDColorIndex.PURPLE


---

# eHUDColorIndex.PURPLEDARK


---

# eHUDColorIndex.PURPLELIGHT


---

# eHUDColorIndex.RADAR_ARMOUR


---

# eHUDColorIndex.RADAR_DAMAGE


---

# eHUDColorIndex.RADAR_HEALTH


---

# eHUDColorIndex.RED


---

# eHUDColorIndex.REDDARK


---

# eHUDColorIndex.REDLIGHT


---

# eHUDColorIndex.SAME_CREW


---

# eHUDColorIndex.SCRIPT_VARIABLE


---

# eHUDColorIndex.SCRIPT_VARIABLE_2


---

# eHUDColorIndex.SHOOTING_RANGE


---

# eHUDColorIndex.SILVER


---

# eHUDColorIndex.SIMPLEBLIP_DEFAULT


---

# eHUDColorIndex.SOCIAL_CLUB


---

# eHUDColorIndex.SPECIAL_RACE_SERIES


---

# eHUDColorIndex.SPECIAL_RACE_SERIES_DARK


---

# eHUDColorIndex.STUNT_1


---

# eHUDColorIndex.STUNT_2


---

# eHUDColorIndex.T


---

# eHUDColorIndex.TDARK


---

# eHUDColorIndex.TECH_GREEN


---

# eHUDColorIndex.TECH_GREEN_DARK


---

# eHUDColorIndex.TECH_GREEN_VERY_DARK


---

# eHUDColorIndex.TECH_RED


---

# eHUDColorIndex.TENNIS


---

# eHUDColorIndex.TREVOR


---

# eHUDColorIndex.TREVOR_DARK


---

# eHUDColorIndex.VIDEO_EDITOR_AMBIENT


---

# eHUDColorIndex.VIDEO_EDITOR_AMBIENT_DARK


---

# eHUDColorIndex.VIDEO_EDITOR_AMBIENT_FADEOUT


---

# eHUDColorIndex.VIDEO_EDITOR_AMBIENT_LIGHT


---

# eHUDColorIndex.VIDEO_EDITOR_AMBIENT_MID


---

# eHUDColorIndex.VIDEO_EDITOR_AUDIO


---

# eHUDColorIndex.VIDEO_EDITOR_AUDIO_FADEOUT


---

# eHUDColorIndex.VIDEO_EDITOR_SCORE


---

# eHUDColorIndex.VIDEO_EDITOR_SCORE_FADEOUT


---

# eHUDColorIndex.VIDEO_EDITOR_TEXT


---

# eHUDColorIndex.VIDEO_EDITOR_TEXT_FADEOUT


---

# eHUDColorIndex.VIDEO_EDITOR_VIDEO


---

# eHUDColorIndex.WAYPOINT


---

# eHUDColorIndex.WAYPOINTDARK


---

# eHUDColorIndex.WAYPOINTLIGHT


---

# eHUDColorIndex.WHITE


---

# eHUDColorIndex.YELLOW


---

# eHUDColorIndex.YELLOWDARK


---

# eHUDColorIndex.YELLOWLIGHT


---

# eHUDColorIndex.YOGA


---

# eIdentifierType

```lua
{
    License: string = license,
    Steam: string = steam,
    Xbox: string = xbl,
    Live: string = live,
    Discord: string = discord,
    FiveM: string = fivem,
    IP: string = ip,
}
```


---

# eIdentifierType


```lua
table
```


---

# eIdentifierType.Discord


---

# eIdentifierType.FiveM


---

# eIdentifierType.IP


---

# eIdentifierType.License


---

# eIdentifierType.Live


---

# eIdentifierType.Steam


---

# eIdentifierType.Xbox


---

# eLibEvents


```lua
table
```


---

# eLibEvents

```lua
{
    emitCallback: string = lib.events.callback.emit,
    receiveCallback: string = lib.events.callback.receive,
    sendNotification: string = lib.game.notification.send,
    zoneAdd: string = lib.game.zone.add,
    zoneUpdate: string = lib.game.zone.update,
    zoneStateChange: string = lib.game.zone.stateChange,
}
```


---

# eLibEvents.emitCallback


---

# eLibEvents.receiveCallback


---

# eLibEvents.sendNotification


---

# eLibEvents.zoneAdd


---

# eLibEvents.zoneStateChange


---

# eLibEvents.zoneUpdate


---

# eMarkerType


```lua
table
```


---

# eMarkerType

```lua
{
    UpsideDownCone: integer = 0,
    VerticalCylinder: integer = 1,
    ThickChevronUp: integer = 2,
    ThinChevronUp: integer = 3,
    CheckeredFlagRect: integer = 4,
    CheckeredFlagCircle: integer = 5,
    VerticleCircle: integer = 6,
    PlaneModel: integer = 7,
    LostMCTransparent: integer = 8,
    LostMC: integer = 9,
    Number0: integer = 10,
    Number1: integer = 11,
    Number2: integer = 12,
    Number3: integer = 13,
    Number4: integer = 14,
    Number5: integer = 15,
    Number6: integer = 16,
    Number7: integer = 17,
    Number8: integer = 18,
    Number9: integer = 19,
    ChevronUpx1: integer = 20,
    ChevronUpx2: integer = 21,
    ChevronUpx3: integer = 22,
    HorizontalCircleFat: integer = 23,
    ReplayIcon: integer = 24,
    HorizontalCircleSkinny: integer = 25,
    HorizontalCircleSkinny_Arrow: integer = 26,
    HorizontalSplitArrowCircle: integer = 27,
    DebugSphere: integer = 28,
    DollarSign: integer = 29,
    HorizontalBars: integer = 30,
    WolfHead: integer = 31,
    QuestionMark: integer = 32,
    PlaneSymbol: integer = 33,
    HelicopterSymbol: integer = 34,
    BoatSymbol: integer = 35,
    CarSymbol: integer = 36,
    MotorcycleSymbol: integer = 37,
    BikeSymbol: integer = 38,
    TruckSymbol: integer = 39,
    ParachuteSymbol: integer = 40,
    undefined1: integer = 41,
    SawbladeSymbol: integer = 42,
    undefined2: integer = 43,
}
```


---

# eMarkerType.BikeSymbol

<img src="https://docs.fivem.net/markers/38.png?raw=true" height="200">


---

# eMarkerType.BoatSymbol

<img src="https://docs.fivem.net/markers/35.png?raw=true" height="200">


---

# eMarkerType.CarSymbol

<img src="https://docs.fivem.net/markers/36.png?raw=true" height="200">


---

# eMarkerType.CheckeredFlagCircle

<img src="https://docs.fivem.net/markers/5.png?raw=true" height="200">


---

# eMarkerType.CheckeredFlagRect

<img src="https://docs.fivem.net/markers/4.png?raw=true" height="200">


---

# eMarkerType.ChevronUpx1

<img src="https://docs.fivem.net/markers/20.png?raw=true" height="200">


---

# eMarkerType.ChevronUpx2

<img src="https://docs.fivem.net/markers/21.png?raw=true" height="200">


---

# eMarkerType.ChevronUpx3

<img src="https://docs.fivem.net/markers/22.png?raw=true" height="200">


---

# eMarkerType.DebugSphere

<img src="https://docs.fivem.net/markers/28.png?raw=true" height="200">


---

# eMarkerType.DollarSign

<img src="https://docs.fivem.net/markers/29.png?raw=true" height="200">


---

# eMarkerType.HelicopterSymbol

<img src="https://docs.fivem.net/markers/34.png?raw=true" height="200">


---

# eMarkerType.HorizontalBars

<img src="https://docs.fivem.net/markers/30.png?raw=true" height="200">


---

# eMarkerType.HorizontalCircleFat

<img src="https://docs.fivem.net/markers/23.png?raw=true" height="200">


---

# eMarkerType.HorizontalCircleSkinny

<img src="https://docs.fivem.net/markers/25.png?raw=true" height="200">


---

# eMarkerType.HorizontalCircleSkinny_Arrow

<img src="https://docs.fivem.net/markers/26.png?raw=true" height="200">


---

# eMarkerType.HorizontalSplitArrowCircle

<img src="https://docs.fivem.net/markers/27.png?raw=true" height="200">


---

# eMarkerType.LostMC

<img src="https://docs.fivem.net/markers/9.png?raw=true" height="200">


---

# eMarkerType.LostMCTransparent

<img src="https://docs.fivem.net/markers/8.png?raw=true" height="200">


---

# eMarkerType.MotorcycleSymbol

<img src="https://docs.fivem.net/markers/37.png?raw=true" height="200">


---

# eMarkerType.Number0

<img src="https://docs.fivem.net/markers/10.png?raw=true" height="200">


---

# eMarkerType.Number1

<img src="https://docs.fivem.net/markers/11.png?raw=true" height="200">


---

# eMarkerType.Number2

<img src="https://docs.fivem.net/markers/12.png?raw=true" height="200">


---

# eMarkerType.Number3

<img src="https://docs.fivem.net/markers/13.png?raw=true" height="200">


---

# eMarkerType.Number4

<img src="https://docs.fivem.net/markers/14.png?raw=true" height="200">


---

# eMarkerType.Number5

<img src="https://docs.fivem.net/markers/15.png?raw=true" height="200">


---

# eMarkerType.Number6

<img src="https://docs.fivem.net/markers/16.png?raw=true" height="200">


---

# eMarkerType.Number7

<img src="https://docs.fivem.net/markers/17.png?raw=true" height="200">


---

# eMarkerType.Number8

<img src="https://docs.fivem.net/markers/18.png?raw=true" height="200">


---

# eMarkerType.Number9

<img src="https://docs.fivem.net/markers/19.png?raw=true" height="200">


---

# eMarkerType.ParachuteSymbol

<img src="https://docs.fivem.net/markers/40.png?raw=true" height="200">


---

# eMarkerType.PlaneModel

<img src="https://docs.fivem.net/markers/7.png?raw=true" height="200">


---

# eMarkerType.PlaneSymbol

<img src="https://docs.fivem.net/markers/33.png?raw=true" height="200">


---

# eMarkerType.QuestionMark

<img src="https://docs.fivem.net/markers/32.png?raw=true" height="200">


---

# eMarkerType.ReplayIcon

<img src="https://docs.fivem.net/markers/24.png?raw=true" height="200">


---

# eMarkerType.SawbladeSymbol

<img src="https://docs.fivem.net/markers/42.png?raw=true" height="200">


---

# eMarkerType.ThickChevronUp

<img src="https://docs.fivem.net/markers/2.png?raw=true" height="200">


---

# eMarkerType.ThinChevronUp

<img src="https://docs.fivem.net/markers/3.png?raw=true" height="200">


---

# eMarkerType.TruckSymbol

<img src="https://docs.fivem.net/markers/39.png?raw=true" height="200">


---

# eMarkerType.UpsideDownCone

<img src="https://docs.fivem.net/markers/0.png?raw=true" height="200">


---

# eMarkerType.VerticalCylinder

<img src="https://docs.fivem.net/markers/1.png?raw=true" height="200">


---

# eMarkerType.VerticleCircle

<img src="https://docs.fivem.net/markers/6.png?raw=true" height="200">


---

# eMarkerType.WolfHead

<img src="https://docs.fivem.net/markers/31.png?raw=true" height="200">


---

# eMarkerType.undefined1

<img src="https://docs.fivem.net/markers/41.png?raw=true" height="200">


---

# eMarkerType.undefined2

<img src="https://docs.fivem.net/markers/43.png?raw=true" height="200">


---

# error


Terminates the last protected function called and returns message as the error object.

Usually, `error` adds some information about the error position at the beginning of the message, if the message is a string.


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-error)


```lua
function error(message: any, level?: integer)
```


```lua
function error(message: string, level: number)
  -> nil
```


---

# eventData

## key


```lua
number
```

## name


```lua
string
```


---

# exports


```lua
function exports(name: string, cb: fun(...any):void)
```


---

# file

 fxmanifest resource metadata

 Resource file


```lua
function file(file: string)
```


---

# files

 fxmanifest resource metadata

 Resource files


```lua
function files(files: string[])
```


---

# fx_version

 fxmanifest resource metadata

 Resource citizenfx manifest version


```lua
function fx_version(version: string)
```


---

# game

 fxmanifest resource metadata

 Resource game version

```lua
game:
   -> "common" -- Runs on any game, but can't access game-specific APIs - only CitizenFX APIs.
   -> "gta4" -- Runs on LibertyM.
   -> "gta5" -- Runs on FiveM.
   -> "rdr3" -- Runs on RedM.
```


```lua
function game(game: "common"|"gta4"|"gta5"|"rdr3")
```


---

# game

```lua
game:
   -> "common" -- Runs on any game, but can't access game-specific APIs - only CitizenFX APIs.
   -> "gta4" -- Runs on LibertyM.
   -> "gta5" -- Runs on FiveM.
   -> "rdr3" -- Runs on RedM.
```


```lua
"common"|"gta4"|"gta5"|"rdr3"
```


---

# games

 fxmanifest resource metadata

 Resource games


```lua
function games(games: "common"|"gta4"|"gta5"|"rdr3"[])
```


---

# get_class_name


```lua
function get_class_name(v: any)
  -> string|nil
```


---

# getfenv


Returns the current environment in use by the function. `f` can be a Lua function or a number that specifies the function at that stack level.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-getfenv)


```lua
function getfenv(f?: integer|fun(...any):...unknown)
  -> table
```


---

# getmetatable


If object does not have a metatable, returns nil. Otherwise, if the object's metatable has a __metatable field, returns the associated value. Otherwise, returns the metatable of the given object.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-getmetatable)


```lua
function getmetatable(object: any)
  -> metatable: table
```


---

# infos


```lua
table
```


---

# infos.author


```lua
unknown
```


---

# infos.description


```lua
unknown
```


---

# infos.name


```lua
unknown
```


---

# io




[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-io)



```lua
iolib
```


---

# io.close


Close `file` or default output file.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-io.close)


```lua
exitcode:
    | "exit"
    | "signal"
```


```lua
function io.close(file?: file*)
  -> suc: boolean?
  2. exitcode: ("exit"|"signal")?
  3. code: integer?
```


---

# io.flush


Saves any written data to default output file.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-io.flush)


```lua
function io.flush()
```


---

# io.input


Sets `file` as the default input file.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-io.input)


```lua
function io.input(file: string|file*)
```


---

# io.lines


------
```lua
for c in io.lines(filename, ...) do
    body
end
```


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-io.lines)


```lua
...(param):
    | "n" -- Reads a numeral and returns it as number.
    | "a" -- Reads the whole file.
   -> "l" -- Reads the next line skipping the end of line.
    | "L" -- Reads the next line keeping the end of line.
```


```lua
function io.lines(filename?: string, ...string|integer|"L"|"a"|"l"...(+1))
  -> fun():any, ...unknown
```


---

# io.open


Opens a file, in the mode specified in the string `mode`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-io.open)


```lua
mode:
   -> "r" -- Read mode.
    | "w" -- Write mode.
    | "a" -- Append mode.
    | "r+" -- Update mode, all previous data is preserved.
    | "w+" -- Update mode, all previous data is erased.
    | "a+" -- Append update mode, previous data is preserved, writing is only allowed at the end of file.
    | "rb" -- Read mode. (in binary mode.)
    | "wb" -- Write mode. (in binary mode.)
    | "ab" -- Append mode. (in binary mode.)
    | "r+b" -- Update mode, all previous data is preserved. (in binary mode.)
    | "w+b" -- Update mode, all previous data is erased. (in binary mode.)
    | "a+b" -- Append update mode, previous data is preserved, writing is only allowed at the end of file. (in binary mode.)
```


```lua
function io.open(filename: string, mode?: "a"|"a+"|"a+b"|"ab"|"r"...(+7))
  -> file*?
  2. errmsg: string?
```


---

# io.output


Sets `file` as the default output file.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-io.output)


```lua
function io.output(file: string|file*)
```


---

# io.popen


Starts program prog in a separated process.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-io.popen)


```lua
mode:
    | "r" -- Read data from this program by `file`.
    | "w" -- Write data to this program by `file`.
```


```lua
function io.popen(prog: string, mode?: "r"|"w")
  -> file*?
  2. errmsg: string?
```


---

# io.read


Reads the `file`, according to the given formats, which specify what to read.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-io.read)


```lua
...(param):
    | "n" -- Reads a numeral and returns it as number.
    | "a" -- Reads the whole file.
   -> "l" -- Reads the next line skipping the end of line.
    | "L" -- Reads the next line keeping the end of line.
```


```lua
function io.read(...string|integer|"L"|"a"|"l"...(+1))
  -> any
  2. ...any
```


---

# io.tmpfile


In case of success, returns a handle for a temporary file.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-io.tmpfile)


```lua
function io.tmpfile()
  -> file*
```


---

# io.type


Checks whether `obj` is a valid file handle.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-io.type)


```lua
return #1:
    | "file" -- Is an open file handle.
    | "closed file" -- Is a closed file handle.
    | `nil` -- Is not a file handle.
```


```lua
function io.type(file: file*)
  -> "closed file"|"file"|`nil`
```


---

# io.write


Writes the value of each of its arguments to default output file.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-io.write)


```lua
function io.write(...any)
  -> file*
  2. errmsg: string?
```


---

# ipairs


Returns three values (an iterator function, the table `t`, and `0`) so that the construction
```lua
    for i,v in ipairs(t) do body end
```
will iterate over the key–value pairs `(1,t[1]), (2,t[2]), ...`, up to the first absent index.


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-ipairs)


```lua
function ipairs(t: <T:table>)
  -> fun(table: <V>[], i?: integer):integer, <V>
  2. <T:table>
  3. i: integer
```


---

# is_class


```lua
function is_class(v: any)
  -> boolean
```


---

# is_function

FiveM | RedM Only


```lua
function is_function(var: any)
  -> boolean
```


---

# is_instance


```lua
function is_instance(v: any)
  -> boolean
```


---

# is_singleton


```lua
function is_singleton(v: any)
  -> boolean
```


---

# lib


```lua
table
```


---

# lib.DiscordField

## inline


```lua
boolean
```

## name


```lua
string
```

## value


```lua
string
```


---

# lib.DiscordSlashCommandChoice

## name


```lua
string
```

## value


```lua
string
```


---

# lib.async


```lua
async
```


---

# lib.cache


```lua
table
```


---

# lib.class


```lua
Class
```


---

# lib.classes


```lua
table
```


---

# lib.classes.color


```lua
Color
```


---

# lib.classes.events


```lua
EventEmitter
```


---

# lib.classes.list


```lua
List
```


---

# lib.classes.locale


```lua
Locale
```


---

# lib.classes.map


```lua
Map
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


```lua
lib.config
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

# lib.config.class


```lua
table
```


---

# lib.config.class.config


```lua
Config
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

# lib.console


```lua
console
```


---

# lib.convar


```lua
table
```


---

# lib.convar.get_type


```lua
function
```


---

# lib.convar.get_value


```lua
function
```


---

# lib.current_resource


```lua
unknown
```


---

# lib.database


```lua
table
```


---

# lib.database.count


```lua
fun(collection: string, query: table, callback: fun(success: boolean, count: number)|fun(success: boolean, error: string))
```


---

# lib.database.delete


```lua
fun(collection: string, query: table, callback: fun(success: boolean, deletedCount: number)|fun(success: boolean, error: string))
```


---

# lib.database.delete_one


```lua
fun(collection: string, query: table, callback: fun(success: boolean, deletedCount: number)|fun(success: boolean, error: string))
```


---

# lib.database.find


```lua
fun(collection: string, query: table, limit: number, callback: fun(success: boolean, documents: table)|fun(success: boolean, error: string))
```


---

# lib.database.find_one


```lua
fun(collection: string, query: table, callback: fun(success: boolean, document: table)|fun(success: boolean, error: string))
```


---

# lib.database.insert


```lua
fun(collection: string, documents: table, callback: fun(success: boolean, error: string)|fun(success: boolean, insertedCount: number, insertedIds: table))
```


---

# lib.database.insert_one


```lua
fun(collection: string, document: table, callback: fun(success: boolean, error: string)|fun(success: boolean, insertedCount: number, insertedIds: table))
```


---

# lib.database.is_ready


```lua
function
```


---

# lib.database.ready


```lua
function
```


---

# lib.database.schema


```lua
lib.database.schema
```


---

# lib.database.schema

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) lib.database.schema:Constructor(name: string, fields: table<string, any>)
```

## Default


```lua
(method) lib.database.schema:Default()
  -> table<string, any>
```

## GetMetatable


```lua
(method) BaseObject:GetMetatable()
  -> table
```

## GetResult


```lua
(method) lib.database.schema:GetResult(result: table<string, any>)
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

## Serialize


```lua
(method) lib.database.schema:Serialize(object: BaseObject)
  -> table<string, any>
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

## fields


```lua
table<string, lib.database.schema.field>
```

## name


```lua
string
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


---

# lib.database.schema.field

## default


```lua
any
```

## name


```lua
string
```

## schema


```lua
(lib.database.schema)?
```

## type


```lua
string
```


---

# lib.database.update


```lua
fun(collection: string, query: table, update: table, callback: fun(success: boolean, error: string)|fun(success: boolean, updatedCount: number))
```


---

# lib.database.update_one


```lua
fun(collection: string, query: table, update: table, callback: fun(success: boolean, error: string)|fun(success: boolean, updatedCount: number))
```


---

# lib.database.validate_object


```lua
function
```


---

# lib.debug


```lua
boolean
```


---

# lib.discord


```lua
BaseObject
```


---

# lib.discord

## AddGuild


```lua
(method) lib.discord:AddGuild(guildId: string)
  -> lib.discord.guild
```

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) lib.discord:Constructor()
```

## DoesGuildExist


```lua
(method) lib.discord:DoesGuildExist(guildId: string)
  -> boolean
```

## GetGuild


```lua
(method) lib.discord:GetGuild(id: string)
  -> lib.discord.guild|nil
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

## IsReady


```lua
(method) lib.discord:IsReady()
  -> boolean
```

## Ready


```lua
(method) lib.discord:Ready(callback: function)
```

## RemoveGuild


```lua
(method) lib.discord:RemoveGuild(guildId: string)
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

## channel


```lua
lib.discord.channel
```

## emit


```lua
(method) EventEmitter:emit(eventName: string, ...any)
  -> nil
```

## events


```lua
table<string, table<number, fun(...vararg)>>
```

## guild


```lua
lib.discord.guild
```

## guilds


```lua
table<string, lib.discord.guild>
```

## message


```lua
lib.discord.message
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## on


```lua
(method) EventEmitter:on(eventName: string, callback: fun(...vararg))
  -> table
```

## remove


```lua
(method) EventEmitter:remove(eventData: table)
  -> nil
```

## slash_command


```lua
lib.discord.slash_command
```

## slash_command_option


```lua
lib.discord.slash_command_option
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```


---

# lib.discord.channel

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) lib.discord.channel:Constructor(id: string)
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

## Send


```lua
(method) lib.discord.channel:Send(message: lib.discord.message)
  -> lib.discord.channel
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

## emit


```lua
(method) EventEmitter:emit(eventName: string, ...any)
  -> nil
```

## events


```lua
table<string, table<number, fun(...vararg)>>
```

## guild


```lua
string
```

## id


```lua
string
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## on


```lua
(method) EventEmitter:on(eventName: string, callback: fun(...vararg))
  -> table
```

## remove


```lua
(method) EventEmitter:remove(eventData: table)
  -> nil
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```


---

# lib.discord.guild

## AddChannel


```lua
(method) lib.discord.guild:AddChannel(channelId: string)
  -> lib.discord.channel
```

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) lib.discord.guild:Constructor(id: string)
```

## DoesChannelExist


```lua
(method) lib.discord.guild:DoesChannelExist(channelId: string)
  -> boolean
```

## GetChannel


```lua
(method) lib.discord.guild:GetChannel(id: string)
  -> lib.discord.channel|nil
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

## channels


```lua
table<string, lib.discord.channel>
```

## emit


```lua
(method) EventEmitter:emit(eventName: string, ...any)
  -> nil
```

## events


```lua
table<string, table<number, fun(...vararg)>>
```

## id


```lua
string
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## on


```lua
(method) EventEmitter:on(eventName: string, callback: fun(...vararg))
  -> table
```

## remove


```lua
(method) EventEmitter:remove(eventData: table)
  -> nil
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```


---

# lib.discord.message

## AddField


```lua
(method) lib.discord.message:AddField(field: lib.DiscordField)
  -> lib.discord.message
```

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) lib.discord.message:Constructor()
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

## SetAuthor


```lua
(method) lib.discord.message:SetAuthor(author: string, image: string)
  -> lib.discord.message
```

## SetAuthorImage


```lua
(method) lib.discord.message:SetAuthorImage(image: string)
  -> lib.discord.message
```

## SetColor


```lua
(method) lib.discord.message:SetColor(color: eDiscordColor)
  -> lib.discord.message
```

## SetFields


```lua
(method) lib.discord.message:SetFields(fields: lib.DiscordField[])
  -> lib.discord.message
```

## SetFooterImage


```lua
(method) lib.discord.message:SetFooterImage(image: string)
  -> lib.discord.message
```

## SetFooterText


```lua
(method) lib.discord.message:SetFooterText(text: string)
  -> lib.discord.message
```

## SetText


```lua
(method) lib.discord.message:SetText(text: string)
  -> lib.discord.message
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

## author


```lua
string
```

## author_image


```lua
string
```

## color


```lua
eDiscordColor
```

## fields


```lua
lib.DiscordField[]
```

## footer_image


```lua
string
```

## footer_text


```lua
string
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

## text


```lua
string
```


---

# lib.discord.slash_command

## AddBooleanOption


```lua
(method) lib.discord.slash_command:AddBooleanOption(name: string, description: string, required: boolean)
  -> lib.discord.slash_command
```

## AddNumberOption


```lua
(method) lib.discord.slash_command:AddNumberOption(name: string, description: string, required: boolean, choices: lib.DiscordSlashCommandChoice[])
  -> lib.discord.slash_command
```

## AddStringOption


```lua
(method) lib.discord.slash_command:AddStringOption(name: string, description: string, required: boolean, choices: lib.DiscordSlashCommandChoice[])
  -> lib.discord.slash_command
```

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) lib.discord.slash_command:Constructor(name: string, description: string, callback: fun(notify: fun(message: string), userId: string, arguments: table<string, any>), roleId?: string)
```

## GetMetatable


```lua
(method) BaseObject:GetMetatable()
  -> table
```

## GetOption


```lua
(method) lib.discord.slash_command:GetOption(name: string)
  -> lib.discord.slash_command_option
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

## HandleArgs


```lua
(method) lib.discord.slash_command:HandleArgs(args: table)
  -> table<string, any>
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

## description


```lua
string
```

## emit


```lua
(method) EventEmitter:emit(eventName: string, ...any)
  -> nil
```

## events


```lua
table<string, table<number, fun(...vararg)>>
```

## name


```lua
string
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## on


```lua
(method) EventEmitter:on(eventName: string, callback: fun(...vararg))
  -> table
```

## options


```lua
lib.discord.slash_command_option[]
```

## remove


```lua
(method) EventEmitter:remove(eventData: table)
  -> nil
```

## role


```lua
string
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```


---

# lib.discord.slash_command_option

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) lib.discord.slash_command_option:Constructor(command: string, name: string, description: string, required: boolean, choices: lib.DiscordSlashCommandChoice[], type: string)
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

## choices


```lua
lib.DiscordSlashCommandChoice[]
```

## description


```lua
string
```

## name


```lua
string
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## required


```lua
boolean
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```


---

# lib.entity

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) lib.entity:Constructor(handle: number)
```

## FreezePosition


```lua
(method) lib.entity:FreezePosition(toggle: boolean)
```

## GetCoords


```lua
(method) lib.entity:GetCoords()
  -> vector4
```

## GetHandle


```lua
(method) lib.entity:GetHandle()
  -> number
```

## GetMetatable


```lua
(method) BaseObject:GetMetatable()
  -> table
```

## GetState


```lua
(method) lib.entity:GetState()
  -> Entity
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

## IsValid


```lua
function lib.entity.IsValid(entity?: Entity)
  -> boolean
```

## SetCoords


```lua
(method) lib.entity:SetCoords(coords: vector3|vector4, no_offset: boolean)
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

## emit


```lua
(method) EventEmitter:emit(eventName: string, ...any)
  -> nil
```

## events


```lua
table<string, table<number, fun(...vararg)>>
```

## handle


```lua
number
```

## model


```lua
nil
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## on


```lua
(method) EventEmitter:on(eventName: string, callback: fun(...vararg))
  -> table
```

## remove


```lua
(method) EventEmitter:remove(eventData: table)
  -> nil
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```

## type


```lua
unknown
```


---

# lib.entity


```lua
table
```


---

# lib.entity.classes


```lua
table
```


---

# lib.entity.classes.entity


```lua
lib.entity
```


---

# lib.entity.classes.local_player


```lua
lib.entity.player.local
```


---

# lib.entity.classes.net_player


```lua
lib.entity.player.net
```


---

# lib.entity.classes.ped


```lua
lib.entity.ped
```


---

# lib.entity.classes.player_ped


```lua
lib.entity.player_ped
```


---

# lib.entity.does_exist


```lua
function
```


---

# lib.entity.freeze_position


```lua
function
```


---

# lib.entity.get_coords


```lua
function
```


---

# lib.entity.is_model_loaded


```lua
function
```


---

# lib.entity.ped

## AddWeapon


```lua
(method) lib.entity.ped:AddWeapon(name: string, ammo: number, forceInHand: boolean)
```

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## ClearBloodDamage


```lua
(method) lib.entity.ped:ClearBloodDamage()
```

## Constructor


```lua
(method) lib.entity.ped:Constructor(handle: number)
```

## FreezePosition


```lua
(method) lib.entity:FreezePosition(toggle: boolean)
```

## GetCoords


```lua
(method) lib.entity:GetCoords()
  -> vector4
```

## GetCurrentWeapon


```lua
(method) lib.entity.ped:GetCurrentWeapon()
  -> number
```

 Get the current equiped weapon hash

## GetHandle


```lua
(method) lib.entity:GetHandle()
  -> number
```

## GetMetatable


```lua
(method) BaseObject:GetMetatable()
  -> table
```

## GetState


```lua
(method) lib.entity:GetState()
  -> Entity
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

## IsValid


```lua
function lib.entity.IsValid(entity?: Entity)
  -> boolean
```

## RemoveWeapon


```lua
(method) lib.entity.ped:RemoveWeapon(name: string)
```

## SetCoords


```lua
(method) lib.entity:SetCoords(coords: vector3|vector4, no_offset: boolean)
```

## SetDefaultComponent


```lua
(method) lib.entity.ped:SetDefaultComponent()
```

## SetRandomComponent


```lua
(method) lib.entity.ped:SetRandomComponent()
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

## coords


```lua
vector4
```

## emit


```lua
(method) EventEmitter:emit(eventName: string, ...any)
  -> nil
```

## events


```lua
table<string, table<number, fun(...vararg)>>
```

## handle


```lua
number
```

## model


```lua
string
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## on


```lua
(method) EventEmitter:on(eventName: string, callback: fun(...vararg))
  -> table
```

## remove


```lua
(method) EventEmitter:remove(eventData: table)
  -> nil
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```

## type


```lua
unknown
```


---

# lib.entity.player.local

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) lib.entity.player.local:Constructor()
```

## GetMetatable


```lua
(method) BaseObject:GetMetatable()
  -> table
```

## GetPed


```lua
(method) lib.entity.player.local:GetPed()
  -> lib.entity.player_ped
```

## GetState


```lua
(method) lib.entity.player.local:GetState()
  -> LocalPlayer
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

## SetMaxWantedLevel


```lua
(method) lib.entity.player.local:SetMaxWantedLevel(level: number)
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

## SetWantedLevel


```lua
(method) lib.entity.player.local:SetWantedLevel(level: number)
```

## SetWantedLevelNow


```lua
(method) lib.entity.player.local:SetWantedLevelNow(level: number)
```

## ShowNotification


```lua
(method) lib.entity.player.local:ShowNotification(message: string, hudColorIndex: eHUDColorIndex, isTranslation: boolean, ...any)
```

## ToString


```lua
(method) BaseObject:ToString()
  -> string
```

## emit


```lua
(method) EventEmitter:emit(eventName: string, ...any)
  -> nil
```

## events


```lua
table<string, table<number, fun(...vararg)>>
```

## id


```lua
unknown
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## on


```lua
(method) EventEmitter:on(eventName: string, callback: fun(...vararg))
  -> table
```

## ped


```lua
lib.entity.player_ped
```

## remove


```lua
(method) EventEmitter:remove(eventData: table)
  -> nil
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```


---

# lib.entity.player.net

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) lib.entity.player.net:Constructor(id: number)
```

## Get


```lua
function lib.entity.player.net.Get(id: number|lib.entity.player.net)
  -> lib.entity.player.net
```

## GetAll


```lua
function lib.entity.player.net.GetAll()
  -> lib.entity.player.net[]
```

## GetAllFromID


```lua
function lib.entity.player.net.GetAllFromID()
  -> string[]
```

## GetByIdentifier


```lua
function lib.entity.player.net.GetByIdentifier(identifier: string)
  -> lib.entity.player.net|nil
```

## GetIdentifier


```lua
function lib.entity.player.net.GetIdentifier(playerId: number, identifierType: eIdentifierType, truncate: boolean)
  -> string
```

## GetMetatable


```lua
(method) BaseObject:GetMetatable()
  -> table
```

## GetName


```lua
(method) lib.entity.player.net:GetName()
  -> string
```

## GetPed


```lua
(method) lib.entity.player.net:GetPed()
  -> lib.entity.player_ped
```

## GetPing


```lua
(method) lib.entity.player.net:GetPing()
  -> number
```

## GetState


```lua
(method) lib.entity.player.net:GetState()
  -> Player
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

## IsValid


```lua
function lib.entity.player.net.IsValid(player?: lib.entity.player.net)
  -> boolean
```

## Kick


```lua
(method) lib.entity.player.net:Kick(reason: string)
```

## Remove


```lua
function lib.entity.player.net.Remove(id: number|lib.entity.player.net)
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

## ShowNotification


```lua
(method) lib.entity.player.net:ShowNotification(message: string, hudColorIndex: eHUDColorIndex, isTranslation: boolean, ...any)
```

## ToString


```lua
(method) BaseObject:ToString()
  -> string
```

## TriggerCallback


```lua
(method) lib.entity.player.net:TriggerCallback(eventName: string, callback: fun(...any):void, ...any)
```

## TriggerEvent


```lua
(method) lib.entity.player.net:TriggerEvent(eventName: string, ...any)
```

## emit


```lua
(method) EventEmitter:emit(eventName: string, ...any)
  -> nil
```

## events


```lua
table<string, table<number, fun(...vararg)>>
```

## id


```lua
number
```

## identifier


```lua
string
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## on


```lua
(method) EventEmitter:on(eventName: string, callback: fun(...vararg))
  -> table
```

## ped


```lua
lib.entity.player_ped
```

## remove


```lua
(method) EventEmitter:remove(eventData: table)
  -> nil
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```


---

# lib.entity.player_ped

## AddWeapon


```lua
(method) lib.entity.ped:AddWeapon(name: string, ammo: number, forceInHand: boolean)
```

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## ClearBloodDamage


```lua
(method) lib.entity.ped:ClearBloodDamage()
```

## Constructor


```lua
(method) lib.entity.player_ped:Constructor(id: number)
```

## FreezePosition


```lua
(method) lib.entity:FreezePosition(toggle: boolean)
```

## GetCoords


```lua
(method) lib.entity:GetCoords()
  -> vector4
```

## GetCurrentWeapon


```lua
(method) lib.entity.ped:GetCurrentWeapon()
  -> number
```

 Get the current equiped weapon hash

## GetHandle


```lua
(method) lib.entity.player_ped:GetHandle()
  -> unknown
```

## GetMetatable


```lua
(method) BaseObject:GetMetatable()
  -> table
```

## GetState


```lua
(method) lib.entity:GetState()
  -> Entity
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

## IsValid


```lua
function lib.entity.IsValid(entity?: Entity)
  -> boolean
```

## RemoveWeapon


```lua
(method) lib.entity.ped:RemoveWeapon(name: string)
```

## Resurrect


```lua
(method) lib.entity.player_ped:Resurrect(coords?: vector4)
```

## SetCoords


```lua
(method) lib.entity:SetCoords(coords: vector3|vector4, no_offset: boolean)
```

## SetDefaultComponent


```lua
(method) lib.entity.ped:SetDefaultComponent()
```

## SetModel


```lua
(async) (method) lib.entity.player_ped:SetModel(model: string|number)
```

## SetRandomComponent


```lua
(method) lib.entity.ped:SetRandomComponent()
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

## coords


```lua
vector4
```

## emit


```lua
(method) EventEmitter:emit(eventName: string, ...any)
  -> nil
```

## events


```lua
table<string, table<number, fun(...vararg)>>
```

## handle


```lua
number
```

## id


```lua
number
```

## model


```lua
string|number
```

## new


```lua
(method) BaseObject:new(...any)
  -> BaseObject
```

## on


```lua
(method) EventEmitter:on(eventName: string, callback: fun(...vararg))
  -> table
```

## remove


```lua
(method) EventEmitter:remove(eventData: table)
  -> nil
```

## super


```lua
(method) BaseObject:super(...any)
  -> unknown|nil
```

## type


```lua
unknown
```


---

# lib.entity.players


```lua
table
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

# lib.entity.set_coords


```lua
function
```


---

# lib.enums


```lua
table
```


---

# lib.error_handler


```lua
table|fun(callback: function, catch: fun(error: string)):any
```


---

# lib.events


```lua
table
```


---

# lib.events.base_event

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) lib.events.base_event:Constructor()
```

## Get


```lua
function lib.events.base_event.Get(id: string)
  -> lib.events.base_event
```

## GetMetatable


```lua
(method) BaseObject:GetMetatable()
  -> table
```

## GetName


```lua
(method) lib.events.base_event:GetName()
  -> string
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

## Remove


```lua
function lib.events.base_event.Remove(event: lib.events.base_event)
  -> boolean
```

## SetCallback


```lua
(method) lib.events.base_event:SetCallback(callback: fun(event: lib.events.base_event|lib.events.net_event, source: number, ...any))
  -> lib.events.base_event
```

## SetHandler


```lua
(method) lib.events.base_event:SetHandler()
  -> lib.events.base_event
```

## SetName


```lua
(method) lib.events.base_event:SetName(name: string)
  -> lib.events.base_event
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

## callback


```lua
fun(...any)
```

## handler


```lua
eventData
```

## id


```lua
string
```

## name


```lua
string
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

## times_triggered


```lua
number
```

## type


```lua
string
```


---

# lib.events.emit


```lua
lib.events.emit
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

# lib.events.net_event

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) lib.events.net_event:Constructor()
```

## Get


```lua
function lib.events.base_event.Get(id: string)
  -> lib.events.base_event
```

## GetMetatable


```lua
(method) BaseObject:GetMetatable()
  -> table
```

## GetName


```lua
(method) lib.events.base_event:GetName()
  -> string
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

## Remove


```lua
function lib.events.base_event.Remove(event: lib.events.base_event)
  -> boolean
```

## SetCallback


```lua
(method) lib.events.base_event:SetCallback(callback: fun(event: lib.events.base_event|lib.events.net_event, source: number, ...any))
  -> lib.events.base_event
```

## SetHandler


```lua
(method) lib.events.net_event:SetHandler()
  -> lib.events.net_event
```

## SetName


```lua
(method) lib.events.base_event:SetName(name: string)
  -> lib.events.base_event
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

## callback


```lua
fun(...any)
```

## handler


```lua
unknown
```

## id


```lua
string
```

## name


```lua
string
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

## times_triggered


```lua
number
```

## type


```lua
string
```


---

# lib.events.on


```lua
lib.events.on
```


---

# lib.events.on

## callback


```lua
fun(eventName: string, callback: fun(response: fun(...any), ...any)|fun(src: number, response: fun(...any), ...any), ...any):void
```

## game


```lua
fun(eventName: string, callback: fun(event: lib.events.base_event, ...any)):lib.events.base_event
```

## internal


```lua
fun(eventName: string, callback: fun(...any)|fun(event: lib.events.base_event, src: boolean|number, ...any)):lib.events.base_event
```

## net


```lua
fun(eventName: string, callback: fun(...any)|fun(event: lib.events.net_event, src: boolean|number, ...any)):lib.events.net_event
```

## secure


```lua
fun(eventName: string, callback: fun(...any)|fun(event: lib.events.net_event, src: boolean|number, ...any)):lib.events.net_event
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

# lib.game.classes


```lua
table
```


---

# lib.game.classes.marker


```lua
Marker
```


---

# lib.game.classes.marker_circle


```lua
MarkerCircle
```


---

# lib.game.classes.zone


```lua
Zone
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
lib.notification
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

# lib.math




[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math)



```lua
mathlib
```


---

# lib.name


```lua
string
```


---

# lib.notification

## CallParentMethod


```lua
(method) BaseObject:CallParentMethod(methodName: string, ...any)
  -> any
```

## Constructor


```lua
(method) lib.notification:Constructor()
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

## Send


```lua
(method) lib.notification:Send(message: string, hudColorIndex: eHudColorIndex, isTranslation: boolean, ...any)
  -> string
```

## SendTo


```lua
(method) lib.notification:SendTo(source: number, message: string, hudColorIndex: eHudColorIndex, isTranslation: boolean, ...any)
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

## event


```lua
string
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


---

# lib.resource


```lua
table
```


---

# lib.resource.does_exist


```lua
function
```


---

# lib.resource.get_metadata


```lua
function
```


---

# lib.set_required_resource


```lua
function lib.set_required_resource(resource?: string)
```


---

# lib.string




[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string)



```lua
stringlib
```


---

# lib.table




[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-table)



```lua
tablelib
```


---

# lib.ui

## Background


```lua
function lib.ui.Background()
```

## BadgeStyle


```lua
table
```

## Banner


```lua
function lib.ui.Banner()
```

## CheckboxStyle


```lua
table
```

## CloseAll


```lua
function lib.ui.CloseAll()
```

## Colour


```lua
table
```

## Controls


```lua
function lib.ui.Controls()
  -> nil
```

Controls

## CurrentIsEqualTo


```lua
function lib.ui.CurrentIsEqualTo(Current: any, To: any, Style: any, DefaultStyle: any)
  -> unknown
```

## CurrentMenu


```lua
nil
```

## Data


```lua
UISize
```

## Description


```lua
function lib.ui.Description()
```

## DisableControlsOnMenu


```lua
function lib.ui.DisableControlsOnMenu()
```

Disable control action

## Enum


```lua
unknown
```

## EnumHeritage


```lua
unknown
```

## GenerateList


```lua
function lib.ui.GenerateList(min: number, max: number)
  -> table
```

## GetCurrentMenu


```lua
function lib.ui.GetCurrentMenu()
  -> UIMenu
```

## GetSafeZoneBounds


```lua
function lib.ui.GetSafeZoneBounds()
  -> table
```

## GetStyleAudio


```lua
function lib.ui.GetStyleAudio()
  -> string
```

## GoActionControl


```lua
function lib.ui.GoActionControl(Controls: any, Action: any)
```

## GoActionControlSlider


```lua
function lib.ui.GoActionControlSlider(Controls: any, Action: any)
```

## GoBack


```lua
function lib.ui.GoBack()
  -> nil
```

GoBack

## GoBackTo


```lua
function lib.ui.GoBackTo(menu: UIMenu, callback: function)
```

GoBackTo

## GoDown


```lua
function lib.ui.GoDown(Options: number)
  -> nil
```

GoDown

## GoUp


```lua
function lib.ui.GoUp(Options: number)
  -> nil
```

GoUp

## IsMouseInBounds


```lua
function lib.ui.IsMouseInBounds(X: any, Y: any, Width: any, Height: any)
  -> boolean
```

## IsVisible


```lua
function lib.ui.IsVisible(Menu: any)
```

## ItemOffset


```lua
number
```

## LastControl


```lua
boolean
```

## MouseBounds


```lua
function lib.ui.MouseBounds(CurrentMenu: any, Selected: any, Option: any, SettingsButton: any)
  -> boolean
```

## Navigation


```lua
function lib.ui.Navigation()
  -> nil
```

Navigation

## NextMenu


```lua
UIMenu
```

## Options


```lua
integer
```

## Panel


```lua
Panel
```

## PanelColour


```lua
table
```

## PlaySound


```lua
unknown
```

## Render


```lua
function lib.ui.Render()
```

## RenderRectangle


```lua
function
```

## RenderSprite


```lua
function
```

## RenderText


```lua
function
```

## ResetDescription


```lua
function lib.ui.ResetDescription()
```

Reset Current Menu description

## SafeZone


```lua
function lib.ui.SafeZone(CurrentMenu: any)
```

## SetDescription


```lua
function lib.ui.SetDescription(CurrentMenu: any, Description: any, Selected: any)
```

## SetScaleformParams


```lua
function lib.ui.SetScaleformParams(scaleform: any, data: any)
```

## SetStyleAudio


```lua
function lib.ui.SetStyleAudio(StyleAudio: string)
  -> void
```

SetStyleAudio

## SetTextEnabled


```lua
function lib.ui.SetTextEnabled(bool: boolean)
```

## Settings


```lua
Settings
```

## StatisticPanelCount


```lua
integer
```

## Subtitle


```lua
function lib.ui.Subtitle()
```

## TextEnabled


```lua
boolean
```

## Visible


```lua
function lib.ui.Visible(Menu: any, Value: any)
  -> unknown
```

## Window


```lua
Window
```

## starts


```lua
function lib.ui.starts(String: any, Start: any)
  -> boolean
```

## visual


```lua
Visual
```


---

# lib.ui


```lua
lib.ui
```


---

# lib.ui.Background


```lua
function lib.ui.Background()
```


---

# lib.ui.BadgeStyle


```lua
table
```


---

# lib.ui.Banner


```lua
function lib.ui.Banner()
```


---

# lib.ui.CheckboxStyle


```lua
table
```


---

# lib.ui.CloseAll


```lua
function lib.ui.CloseAll()
```


---

# lib.ui.Colour


```lua
table
```


---

# lib.ui.Controls

Controls


```lua
function lib.ui.Controls()
  -> nil
```


---

# lib.ui.CurrentIsEqualTo


```lua
function lib.ui.CurrentIsEqualTo(Current: any, To: any, Style: any, DefaultStyle: any)
  -> unknown
```


---

# lib.ui.CurrentMenu


```lua
nil
```


```lua
nil
```


```lua
any
```


```lua
nil
```


```lua
nil
```


---

# lib.ui.CurrentMenu.Index


```lua
integer
```


---

# lib.ui.CurrentMenu.Pagination.Maximum


```lua
integer
```


---

# lib.ui.CurrentMenu.Pagination.Minimum


```lua
integer
```


---

# lib.ui.CurrentMenu.open


```lua
boolean
```


```lua
boolean
```


---

# lib.ui.Data


```lua
UISize
```


---

# lib.ui.Description


```lua
function lib.ui.Description()
```


---

# lib.ui.DisableControlsOnMenu

Disable control action


```lua
function lib.ui.DisableControlsOnMenu()
```


---

# lib.ui.Enum


```lua
unknown
```


---

# lib.ui.EnumHeritage


---

# lib.ui.EnumHeritage


```lua
unknown
```


---

# lib.ui.GenerateList


```lua
function lib.ui.GenerateList(min: number, max: number)
  -> table
```


---

# lib.ui.GetCurrentMenu


```lua
function lib.ui.GetCurrentMenu()
  -> UIMenu
```


---

# lib.ui.GetSafeZoneBounds


```lua
function lib.ui.GetSafeZoneBounds()
  -> table
```


---

# lib.ui.GetStyleAudio


```lua
function lib.ui.GetStyleAudio()
  -> string
```


---

# lib.ui.GoActionControl


```lua
function lib.ui.GoActionControl(Controls: any, Action: any)
```


---

# lib.ui.GoActionControlSlider


```lua
function lib.ui.GoActionControlSlider(Controls: any, Action: any)
```


---

# lib.ui.GoBack

GoBack


```lua
function lib.ui.GoBack()
  -> nil
```


---

# lib.ui.GoBackTo

GoBackTo


```lua
function lib.ui.GoBackTo(menu: UIMenu, callback: function)
```


---

# lib.ui.GoDown

GoDown


```lua
function lib.ui.GoDown(Options: number)
  -> nil
```


---

# lib.ui.GoUp

GoUp


```lua
function lib.ui.GoUp(Options: number)
  -> nil
```


---

# lib.ui.IsMouseInBounds


```lua
function lib.ui.IsMouseInBounds(X: any, Y: any, Width: any, Height: any)
  -> boolean
```


---

# lib.ui.IsVisible


```lua
function lib.ui.IsVisible(Menu: any)
```


---

# lib.ui.ItemOffset


```lua
number
```


```lua
integer
```


```lua
integer
```


```lua
integer
```


```lua
number
```


```lua
number
```


```lua
number
```


```lua
integer
```


```lua
number
```


```lua
number
```


```lua
number
```


```lua
number
```


```lua
number
```


```lua
number
```


```lua
number
```


```lua
number
```


```lua
number
```


```lua
number
```


```lua
number
```


```lua
number
```


---

# lib.ui.LastControl


```lua
boolean
```


```lua
boolean
```


```lua
boolean
```


```lua
boolean
```


```lua
boolean
```


---

# lib.ui.MouseBounds


```lua
function lib.ui.MouseBounds(CurrentMenu: any, Selected: any, Option: any, SettingsButton: any)
  -> boolean
```


---

# lib.ui.Navigation

Navigation


```lua
function lib.ui.Navigation()
  -> nil
```


---

# lib.ui.NextMenu


```lua
UIMenu
```


```lua
nil
```


```lua
nil
```


```lua
UIMenu
```


```lua
nil
```


```lua
nil
```


```lua
UIMenu
```


```lua
nil
```


```lua
nil
```


```lua
UIMenu
```


```lua
any
```


---

# lib.ui.Options


```lua
integer
```


```lua
integer
```


```lua
integer
```


```lua
integer
```


```lua
integer
```


```lua
number
```


```lua
number
```


```lua
number
```


```lua
number
```


```lua
number
```


```lua
number
```


```lua
number
```


```lua
number
```


---

# lib.ui.Panel


```lua
Panel
```


---

# lib.ui.PanelColour


```lua
table
```


---

# lib.ui.PlaySound


```lua
unknown
```


---

# lib.ui.Render


```lua
function lib.ui.Render()
```


---

# lib.ui.RenderRectangle


```lua
function
```


---

# lib.ui.RenderSprite


```lua
function
```


---

# lib.ui.RenderText


```lua
function
```


---

# lib.ui.ResetDescription

Reset Current Menu description


```lua
function lib.ui.ResetDescription()
```


---

# lib.ui.SafeZone


```lua
function lib.ui.SafeZone(CurrentMenu: any)
```


---

# lib.ui.SetDescription


```lua
function lib.ui.SetDescription(CurrentMenu: any, Description: any, Selected: any)
```


---

# lib.ui.SetScaleformParams


```lua
function lib.ui.SetScaleformParams(scaleform: any, data: any)
```


---

# lib.ui.SetStyleAudio

SetStyleAudio


```lua
function lib.ui.SetStyleAudio(StyleAudio: string)
  -> void
```


---

# lib.ui.SetTextEnabled


```lua
function lib.ui.SetTextEnabled(bool: boolean)
```


---

# lib.ui.Settings


```lua
Settings
```


---

# lib.ui.Settings.Audio.Use


```lua
string
```


---

# lib.ui.StatisticPanelCount


```lua
integer
```


```lua
integer
```


```lua
number
```


```lua
integer
```


```lua
number
```


```lua
number
```


---

# lib.ui.Subtitle


```lua
function lib.ui.Subtitle()
```


---

# lib.ui.TextEnabled


```lua
boolean
```


```lua
boolean
```


```lua
boolean
```


```lua
boolean
```


```lua
boolean
```


```lua
boolean
```


```lua
boolean
```


```lua
boolean
```


---

# lib.ui.Visible


```lua
function lib.ui.Visible(Menu: any, Value: any)
  -> unknown
```


---

# lib.ui.Window


```lua
Window
```


---

# lib.ui.Window.Heritage


```lua
table
```


---

# lib.ui.Window.Heritage.RegisterBackground


```lua
function Window.Heritage.RegisterBackground()
```


---

# lib.ui.Window.Heritage.RegisterFirstParent


```lua
function Window.Heritage.RegisterFirstParent(currentIndex: number)
```


---

# lib.ui.Window.Heritage.RegisterSecondParent


```lua
function Window.Heritage.RegisterSecondParent(currentIndex: number)
```


---

# lib.ui.Window.Heritage.Render


```lua
function Window.Heritage.Render()
```


---

# lib.ui.starts


```lua
function lib.ui.starts(String: any, Start: any)
  -> boolean
```


---

# lib.ui.visual


```lua
Visual
```


---

# lib.uuid


```lua
function
```


---

# load


Loads a chunk.

If `chunk` is a string, the chunk is this string. If `chunk` is a function, `load` calls it repeatedly to get the chunk pieces. Each call to `chunk` must return a string that concatenates with previous results. A return of an empty string, `nil`, or no value signals the end of the chunk.


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-load)


```lua
mode:
    | "b" -- Only binary chunks.
    | "t" -- Only text chunks.
   -> "bt" -- Both binary and text.
```


```lua
function load(chunk: string|function, chunkname?: string, mode?: "b"|"bt"|"t", env?: table)
  -> function?
  2. error_message: string?
```


---

# loadfile


Loads a chunk from file `filename` or from the standard input, if no file name is given.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-loadfile)


```lua
mode:
    | "b" -- Only binary chunks.
    | "t" -- Only text chunks.
   -> "bt" -- Both binary and text.
```


```lua
function loadfile(filename?: string, mode?: "b"|"bt"|"t", env?: table)
  -> function?
  2. error_message: string?
```


---

# loadstring


Loads a chunk from the given string.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-loadstring)


```lua
function loadstring(text: string, chunkname?: string)
  -> function?
  2. error_message: string?
```


---

# lua54

 fxmanifest resource metadata

 Resource lua version use lua 5.4

```lua
lua_version:
   -> 'yes' -- Lua 5.4 GLM
   -> 'no' -- CfxLua 5.3
```


```lua
function lua54(lua_version: 'no'|'yes')
```


---

# lua_version

```lua
lua_version:
   -> 'yes' -- Lua 5.4 GLM
   -> 'no' -- CfxLua 5.3
```


```lua
'no'|'yes'
```


---

# math




[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math)



```lua
mathlib
```


---

# math.abs


Returns the absolute value of `x`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.abs)


```lua
function math.abs(x: <Number:number>)
  -> <Number:number>
```


---

# math.acos


Returns the arc cosine of `x` (in radians).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.acos)


```lua
function math.acos(x: number)
  -> number
```


---

# math.asin


Returns the arc sine of `x` (in radians).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.asin)


```lua
function math.asin(x: number)
  -> number
```


---

# math.atan


Returns the arc tangent of `y/x` (in radians).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.atan)


```lua
function math.atan(y: number, x?: number)
  -> number
```


---

# math.atan2


Returns the arc tangent of `y/x` (in radians).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.atan2)


```lua
function math.atan2(y: number, x: number)
  -> number
```


---

# math.ceil


Returns the smallest integral value larger than or equal to `x`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.ceil)


```lua
function math.ceil(x: number)
  -> integer
```


---

# math.cos


Returns the cosine of `x` (assumed to be in radians).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.cos)


```lua
function math.cos(x: number)
  -> number
```


---

# math.cosh


Returns the hyperbolic cosine of `x` (assumed to be in radians).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.cosh)


```lua
function math.cosh(x: number)
  -> number
```


---

# math.deg


Converts the angle `x` from radians to degrees.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.deg)


```lua
function math.deg(x: number)
  -> number
```


---

# math.exp


Returns the value `e^x` (where `e` is the base of natural logarithms).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.exp)


```lua
function math.exp(x: number)
  -> number
```


---

# math.floor


Returns the largest integral value smaller than or equal to `x`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.floor)


```lua
function math.floor(x: number)
  -> integer
```


---

# math.fmod


Returns the remainder of the division of `x` by `y` that rounds the quotient towards zero.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.fmod)


```lua
function math.fmod(x: number, y: number)
  -> number
```


---

# math.frexp


Decompose `x` into tails and exponents. Returns `m` and `e` such that `x = m * (2 ^ e)`, `e` is an integer and the absolute value of `m` is in the range [0.5, 1) (or zero when `x` is zero).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.frexp)


```lua
function math.frexp(x: number)
  -> m: number
  2. e: number
```


---

# math.ldexp


Returns `m * (2 ^ e)` .

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.ldexp)


```lua
function math.ldexp(m: number, e: number)
  -> number
```


---

# math.log


Returns the logarithm of `x` in the given base.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.log)


```lua
function math.log(x: number, base?: integer)
  -> number
```


---

# math.log10


Returns the base-10 logarithm of x.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.log10)


```lua
function math.log10(x: number)
  -> number
```


---

# math.max


Returns the argument with the maximum value, according to the Lua operator `<`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.max)


```lua
function math.max(x: <Number:number>, ...<Number:number>)
  -> <Number:number>
```


---

# math.min


Returns the argument with the minimum value, according to the Lua operator `<`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.min)


```lua
function math.min(x: <Number:number>, ...<Number:number>)
  -> <Number:number>
```


---

# math.modf


Returns the integral part of `x` and the fractional part of `x`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.modf)


```lua
function math.modf(x: number)
  -> integer
  2. number
```


---

# math.pow


Returns `x ^ y` .

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.pow)


```lua
function math.pow(x: number, y: number)
  -> number
```


---

# math.rad


Converts the angle `x` from degrees to radians.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.rad)


```lua
function math.rad(x: number)
  -> number
```


---

# math.random


* `math.random()`: Returns a float in the range [0,1).
* `math.random(n)`: Returns a integer in the range [1, n].
* `math.random(m, n)`: Returns a integer in the range [m, n].


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.random)


```lua
function math.random(m: integer, n: integer)
  -> integer
```


---

# math.randomseed


* `math.randomseed(x, y)`: Concatenate `x` and `y` into a 128-bit `seed` to reinitialize the pseudo-random generator.
* `math.randomseed(x)`: Equate to `math.randomseed(x, 0)` .
* `math.randomseed()`: Generates a seed with a weak attempt for randomness.


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.randomseed)


```lua
function math.randomseed(x?: integer, y?: integer)
```


---

# math.round


```lua
function math.round(number: number, decimals: number)
  -> number
```


---

# math.sin


Returns the sine of `x` (assumed to be in radians).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.sin)


```lua
function math.sin(x: number)
  -> number
```


---

# math.sinh


Returns the hyperbolic sine of `x` (assumed to be in radians).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.sinh)


```lua
function math.sinh(x: number)
  -> number
```


---

# math.sqrt


Returns the square root of `x`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.sqrt)


```lua
function math.sqrt(x: number)
  -> number
```


---

# math.tan


Returns the tangent of `x` (assumed to be in radians).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.tan)


```lua
function math.tan(x: number)
  -> number
```


---

# math.tanh


Returns the hyperbolic tangent of `x` (assumed to be in radians).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.tanh)


```lua
function math.tanh(x: number)
  -> number
```


---

# math.tointeger


Miss locale <math.tointeger>

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.tointeger)


```lua
function math.tointeger(x: any)
  -> integer?
```


---

# math.trim


```lua
function math.trim(number: string|number)
  -> number|nil
```


---

# math.type


Miss locale <math.type>

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.type)


```lua
return #1:
    | "integer"
    | "float"
    | 'nil'
```


```lua
function math.type(x: any)
  -> "float"|"integer"|'nil'
```


---

# math.ult


Miss locale <math.ult>

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-math.ult)


```lua
function math.ult(m: integer, n: integer)
  -> boolean
```


---

# module


Creates a module.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-module)


```lua
function module(name: string, ...any)
```


---

# newproxy


```lua
function newproxy(proxy: boolean|table|userdata)
  -> userdata
```


---

# next


Allows a program to traverse all fields of a table. Its first argument is a table and its second argument is an index in this table. A call to `next` returns the next index of the table and its associated value. When called with `nil` as its second argument, `next` returns an initial index and its associated value. When called with the last index, or with `nil` in an empty table, `next` returns `nil`. If the second argument is absent, then it is interpreted as `nil`. In particular, you can use `next(t)` to check whether a table is empty.

The order in which the indices are enumerated is not specified, *even for numeric indices*. (To traverse a table in numerical order, use a numerical `for`.)

The behavior of `next` is undefined if, during the traversal, you assign any value to a non-existent field in the table. You may however modify existing fields. In particular, you may set existing fields to nil.


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-next)


```lua
function next(table: table<<K>, <V>>, index?: <K>)
  -> <K>?
  2. <V>?
```


---

# os




[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-os)



```lua
oslib
```


---

# os.clock


Returns an approximation of the amount in seconds of CPU time used by the program.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-os.clock)


```lua
function os.clock()
  -> number
```


---

# os.date


Returns a string or a table containing date and time, formatted according to the given string `format`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-os.date)


```lua
function os.date(format?: string, time?: integer)
  -> string|osdate
```


---

# os.difftime


Returns the difference, in seconds, from time `t1` to time `t2`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-os.difftime)


```lua
function os.difftime(t2: integer, t1: integer)
  -> integer
```


---

# os.execute


Passes `command` to be executed by an operating system shell.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-os.execute)


```lua
exitcode:
    | "exit"
    | "signal"
```


```lua
function os.execute(command?: string)
  -> suc: boolean?
  2. exitcode: ("exit"|"signal")?
  3. code: integer?
```


---

# os.exit


Calls the ISO C function `exit` to terminate the host program.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-os.exit)


```lua
function os.exit(code?: boolean|integer, close?: boolean)
```


---

# os.getenv


Returns the value of the process environment variable `varname`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-os.getenv)


```lua
function os.getenv(varname: string)
  -> string?
```


---

# os.remove


Deletes the file with the given name.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-os.remove)


```lua
function os.remove(filename: string)
  -> suc: boolean
  2. errmsg: string?
```


---

# os.rename


Renames the file or directory named `oldname` to `newname`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-os.rename)


```lua
function os.rename(oldname: string, newname: string)
  -> suc: boolean
  2. errmsg: string?
```


---

# os.setlocale


Sets the current locale of the program.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-os.setlocale)


```lua
category:
   -> "all"
    | "collate"
    | "ctype"
    | "monetary"
    | "numeric"
    | "time"
```


```lua
function os.setlocale(locale: string|nil, category?: "all"|"collate"|"ctype"|"monetary"|"numeric"...(+1))
  -> localecategory: string
```


---

# os.time


Returns the current time when called without arguments, or a time representing the local date and time specified by the given table.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-os.time)


```lua
function os.time(date?: osdateparam)
  -> integer
```


---

# os.tmpname


Returns a string with a file name that can be used for a temporary file.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-os.tmpname)


```lua
function os.tmpname()
  -> string
```


---

# package




[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-package)



```lua
packagelib
```


---

# package.config


A string describing some compile-time configurations for packages.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-package.config)



```lua
string
```


---

# package.loaders


A table used by `require` to control how to load modules.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-package.loaders)



```lua
table
```


---

# package.loadlib


Dynamically links the host program with the C library `libname`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-package.loadlib)


```lua
function package.loadlib(libname: string, funcname: string)
  -> any
```


---

# package.searchers


A table used by `require` to control how to load modules.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-package.searchers)



```lua
table
```


---

# package.searchpath


Searches for the given `name` in the given `path`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-package.searchpath)


```lua
function package.searchpath(name: string, path: string, sep?: string, rep?: string)
  -> filename: string?
  2. errmsg: string?
```


---

# package.seeall


Sets a metatable for `module` with its `__index` field referring to the global environment, so that this module inherits values from the global environment. To be used as an option to function `module` .

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-package.seeall)


```lua
function package.seeall(module: table)
```


---

# pairs


If `t` has a metamethod `__pairs`, calls it with t as argument and returns the first three results from the call.

Otherwise, returns three values: the [next](http://www.lua.org/manual/5.4/manual.html#pdf-next) function, the table `t`, and `nil`, so that the construction
```lua
    for k,v in pairs(t) do body end
```
will iterate over all key–value pairs of table `t`.

See function [next](http://www.lua.org/manual/5.4/manual.html#pdf-next) for the caveats of modifying the table during its traversal.


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-pairs)


```lua
function pairs(t: <T:table>)
  -> fun(table: table<<K>, <V>>, index?: <K>):<K>, <V>
  2. <T:table>
```


---

# pcall


Calls the function `f` with the given arguments in *protected mode*. This means that any error inside `f` is not propagated; instead, `pcall` catches the error and returns a status code. Its first result is the status code (a boolean), which is true if the call succeeds without errors. In such case, `pcall` also returns all results from the call, after this first result. In case of any error, `pcall` returns `false` plus the error object.


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-pcall)


```lua
function pcall(f: fun(...any):...unknown, arg1?: any, ...any)
  -> success: boolean
  2. result: any
  3. ...any
```


---

# print


Receives any number of arguments and prints their values to `stdout`, converting each argument to a string following the same rules of [tostring](http://www.lua.org/manual/5.4/manual.html#pdf-tostring).
The function print is not intended for formatted output, but only as a quick way to show a value, for instance for debugging. For complete control over the output, use [string.format](http://www.lua.org/manual/5.4/manual.html#pdf-string.format) and [io.write](http://www.lua.org/manual/5.4/manual.html#pdf-io.write).


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-print)


```lua
function print(...any)
```


```lua
function
```


---

# rawequal


Checks whether v1 is equal to v2, without invoking the `__eq` metamethod.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-rawequal)


```lua
function rawequal(v1: any, v2: any)
  -> boolean
```


---

# rawget


Gets the real value of `table[index]`, without invoking the `__index` metamethod.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-rawget)


```lua
function rawget(table: table, index: any)
  -> any
```


---

# rawlen


Returns the length of the object `v`, without invoking the `__len` metamethod.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-rawlen)


```lua
function rawlen(v: string|table)
  -> len: integer
```


---

# rawset


Sets the real value of `table[index]` to `value`, without using the `__newindex` metavalue. `table` must be a table, `index` any value different from `nil` and `NaN`, and `value` any Lua value.
This function returns `table`.


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-rawset)


```lua
function rawset(table: table, index: any, value: any)
  -> table
```


---

# repository

 fxmanifest resource metadata

 Resource repository


```lua
function repository(repository: string)
```


---

# require


Loads the given module, returns any value returned by the searcher(`true` when `nil`). Besides that value, also returns as a second result the loader data returned by the searcher, which indicates how `require` found the module. (For instance, if the module came from a file, this loader data is the file path.)

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-require)


```lua
function require(modname: string)
  -> unknown
  2. loaderdata: unknown
```


```lua
function require(modname: string)
  -> any
```


---

# select


If `index` is a number, returns all arguments after argument number `index`; a negative number indexes from the end (`-1` is the last argument). Otherwise, `index` must be the string `"#"`, and `select` returns the total number of extra arguments it received.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-select)


```lua
index:
    | "#"
```


```lua
function select(index: integer|"#", ...any)
  -> any
```


---

# server_script

 fxmanifest resource metadata

 Resource server script


```lua
function server_script(server_script: string)
```


---

# server_scripts

 fxmanifest resource metadata

 Resource server scripts list


```lua
function server_scripts(server_scripts: table)
```


---

# setfenv


Sets the environment to be used by the given function.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-setfenv)


```lua
function setfenv(f: fun(...any):...integer|unknown, table: table)
  -> function
```


---

# setmetatable


Sets the metatable for the given table. If `metatable` is `nil`, removes the metatable of the given table. If the original metatable has a `__metatable` field, raises an error.

This function returns `table`.

To change the metatable of other types from Lua code, you must use the debug library ([§6.10](http://www.lua.org/manual/5.4/manual.html#6.10)).


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-setmetatable)


```lua
function setmetatable(table: table, metatable?: table|metatable)
  -> table
```


---

# shared_script

 fxmanifest resource metadata

 Resource shared script


```lua
function shared_script(shared_script: string)
```


---

# shared_scripts

 fxmanifest resource metadata

 Resource shared scripts list


```lua
function shared_scripts(shared_scripts: table)
```


---

# string




[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string)



```lua
stringlib
```


---

# string.byte


Returns the internal numeric codes of the characters `s[i], s[i+1], ..., s[j]`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.byte)


```lua
function string.byte(s: string|number, i?: integer, j?: integer)
  -> ...integer
```


---

# string.char


Returns a string with length equal to the number of arguments, in which each character has the internal numeric code equal to its corresponding argument.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.char)


```lua
function string.char(byte: integer, ...integer)
  -> string
```


---

# string.dump


Returns a string containing a binary representation (a *binary chunk*) of the given function.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.dump)


```lua
function string.dump(f: fun(...any):...unknown, strip?: boolean)
  -> string
```


---

# string.find


Looks for the first match of `pattern` (see [§6.4.1](http://www.lua.org/manual/5.4/manual.html#6.4.1)) in the string.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.find)

@*return* `start`

@*return* `end`

@*return* `...` — captured


```lua
function string.find(s: string|number, pattern: string|number, init?: integer, plain?: boolean)
  -> start: integer|nil
  2. end: integer|nil
  3. ...any
```


---

# string.format


Returns a formatted version of its variable number of arguments following the description given in its first argument.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.format)


```lua
function string.format(s: string|number, ...any)
  -> string
```


---

# string.gmatch


Returns an iterator function that, each time it is called, returns the next captures from `pattern` (see [§6.4.1](http://www.lua.org/manual/5.4/manual.html#6.4.1)) over the string s.

As an example, the following loop will iterate over all the words from string s, printing one per line:
```lua
    s =
"hello world from Lua"
    for w in string.gmatch(s, "%a+") do
        print(w)
    end
```


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.gmatch)


```lua
function string.gmatch(s: string|number, pattern: string|number, init?: integer)
  -> fun():string, ...unknown
```


---

# string.gsub


Returns a copy of s in which all (or the first `n`, if given) occurrences of the `pattern` (see [§6.4.1](http://www.lua.org/manual/5.4/manual.html#6.4.1)) have been replaced by a replacement string specified by `repl`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.gsub)


```lua
function string.gsub(s: string|number, pattern: string|number, repl: string|number|function|table, n?: integer)
  -> string
  2. count: integer
```


---

# string.hash

Return hashed string


```lua
function string.hash(str: string|number)
  -> number
```


---

# string.len


Returns its length.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.len)


```lua
function string.len(s: string|number)
  -> integer
```


---

# string.lower


Returns a copy of this string with all uppercase letters changed to lowercase.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.lower)


```lua
function string.lower(s: string|number)
  -> string
```


---

# string.match


Looks for the first match of `pattern` (see [§6.4.1](http://www.lua.org/manual/5.4/manual.html#6.4.1)) in the string.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.match)


```lua
function string.match(s: string|number, pattern: string|number, init?: integer)
  -> ...any
```


---

# string.pack


Returns a binary string containing the values `v1`, `v2`, etc. packed (that is, serialized in binary form) according to the format string `fmt` (see [§6.4.2](http://www.lua.org/manual/5.4/manual.html#6.4.2)) .

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.pack)


```lua
function string.pack(fmt: string, v1: string|number, v2?: string|number, ...string|number)
  -> binary: string
```


---

# string.packsize


Returns the size of a string resulting from `string.pack` with the given format string `fmt` (see [§6.4.2](http://www.lua.org/manual/5.4/manual.html#6.4.2)) .

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.packsize)


```lua
function string.packsize(fmt: string)
  -> integer
```


---

# string.reduce


```lua
function string.reduce(str: string, maxLen: number)
  -> string
```


---

# string.rep


Returns a string that is the concatenation of `n` copies of the string `s` separated by the string `sep`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.rep)


```lua
function string.rep(s: string|number, n: integer, sep?: string|number)
  -> string
```


---

# string.reverse


Returns a string that is the string `s` reversed.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.reverse)


```lua
function string.reverse(s: string|number)
  -> string
```


---

# string.spacerSplit


```lua
function string.spacerSplit(str: string)
  -> table
```


---

# string.split


```lua
function string.split(str: string, sep: string)
  -> table
```


---

# string.start


```lua
function string.start(str: string, start: any)
  -> string
```


---

# string.sub


Returns the substring of the string that starts at `i` and continues until `j`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.sub)


```lua
function string.sub(s: string|number, i: integer, j?: integer)
  -> string
```


---

# string.toVector2


```lua
function string.toVector2(str: string)
  -> vector2
```


---

# string.toVector3


```lua
function string.toVector3(str: string)
  -> vector3
```


---

# string.toVector4


```lua
function string.toVector4(str: string)
  -> vector4
```


---

# string.unpack


Returns the values packed in string according to the format string `fmt` (see [§6.4.2](http://www.lua.org/manual/5.4/manual.html#6.4.2)) .

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.unpack)


```lua
function string.unpack(fmt: string, s: string, pos?: integer)
  -> ...any
  2. offset: integer
```


---

# string.upper


Returns a copy of this string with all lowercase letters changed to uppercase.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-string.upper)


```lua
function string.upper(s: string|number)
  -> string
```


---

# table




[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-table)



```lua
tablelib
```


---

# table.clone

credits to https://github.com/esx-framework/


```lua
function table.clone(tbl: table)
  -> table
```


---

# table.concat


Given a list where all elements are strings or numbers, returns the string `list[i]..sep..list[i+1] ··· sep..list[j]`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-table.concat)


```lua
function table.concat(list: table, sep?: string, i?: integer, j?: integer)
  -> string
```


---

# table.empty


```lua
function table.empty(tbl: table)
  -> boolean
```


---

# table.filter


```lua
function table.filter(tbl: table, callback: fun(key: string|number, value: any):boolean, single: boolean)
  -> table|false
```


---

# table.foreach


Executes the given f over all elements of table. For each element, f is called with the index and respective value as arguments. If f returns a non-nil value, then the loop is broken, and this value is returned as the final value of foreach.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-table.foreach)


```lua
function table.foreach(list: any, callback: fun(key: string, value: any):<T>|nil)
  -> <T>|nil
```


```lua
function table.foreach(tbl: table, callback: fun(key: string|number, value: any))
```


---

# table.foreachi


Executes the given f over the numerical indices of table. For each index, f is called with the index and respective value as arguments. Indices are visited in sequential order, from 1 to n, where n is the size of the table. If f returns a non-nil value, then the loop is broken and this value is returned as the result of foreachi.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-table.foreachi)


```lua
function table.foreachi(list: any, callback: fun(key: string, value: any):<T>|nil)
  -> <T>|nil
```


---

# table.get


```lua
function table.get(tbl: table, key: string|number)
  -> any
```


---

# table.getn


Returns the number of elements in the table. This function is equivalent to `#list`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-table.getn)


```lua
function table.getn(list: <T>[])
  -> integer
```


---

# table.insert


Inserts element `value` at position `pos` in `list`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-table.insert)


```lua
function table.insert(list: table, pos: integer, value: any)
```


---

# table.maxn


Returns the largest positive numerical index of the given table, or zero if the table has no positive numerical indices.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-table.maxn)


```lua
function table.maxn(table: table)
  -> integer
```


---

# table.move


Moves elements from table `a1` to table `a2`.
```lua
a2[t],··· =
a1[f],···,a1[e]
return a2
```


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-table.move)


```lua
function table.move(a1: table, f: integer, e: integer, t: integer, a2?: table)
  -> a2: table
```


---

# table.overload


```lua
function table.overload(callback: fun(varargs: any):any, methods: table)
  -> table
```


---

# table.pack


Returns a new table with all arguments stored into keys `1`, `2`, etc. and with a field `"n"` with the total number of arguments.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-table.pack)


```lua
function table.pack(...any)
  -> table
```


---

# table.remove


Removes from `list` the element at position `pos`, returning the value of the removed element.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-table.remove)


```lua
function table.remove(list: table, pos?: integer)
  -> any
```


---

# table.set


```lua
function table.set(tbl: table, key: string|number, value: any)
```


---

# table.sizeOf


```lua
function table.sizeOf(tbl: table)
  -> number
```


---

# table.sort


Sorts list elements in a given order, *in-place*, from `list[1]` to `list[#list]`.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-table.sort)


```lua
function table.sort(list: <T>[], comp?: fun(a: <T>, b: <T>):boolean)
```


---

# table.unpack


Returns the elements from the given list. This function is equivalent to
```lua
    return list[i], list[i+1], ···, list[j]
```
By default, `i` is `1` and `j` is `#list`.


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-table.unpack)


```lua
function table.unpack(list: <T>[], i?: integer, j?: integer)
  -> ...<T>
```


---

# tonumber


When called with no `base`, `tonumber` tries to convert its argument to a number. If the argument is already a number or a string convertible to a number, then `tonumber` returns this number; otherwise, it returns `fail`.

The conversion of strings can result in integers or floats, according to the lexical conventions of Lua (see [§3.1](http://www.lua.org/manual/5.4/manual.html#3.1)). The string may have leading and trailing spaces and a sign.


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-tonumber)


```lua
function tonumber(e: any)
  -> number?
```


---

# tostring


Receives a value of any type and converts it to a string in a human-readable format.

If the metatable of `v` has a `__tostring` field, then `tostring` calls the corresponding value with `v` as argument, and uses the result of the call as its result. Otherwise, if the metatable of `v` has a `__name` field with a string value, `tostring` may use that string in its final result.

For complete control of how numbers are converted, use [string.format](http://www.lua.org/manual/5.4/manual.html#pdf-string.format).


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-tostring)


```lua
function tostring(v: any)
  -> string
```


---

# type


Returns the type of its only argument, coded as a string. The possible results of this function are `"nil"` (a string, not the value `nil`), `"number"`, `"string"`, `"boolean"`, `"table"`, `"function"`, `"thread"`, and `"userdata"`.


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-type)


```lua
type:
    | "nil"
    | "number"
    | "string"
    | "boolean"
    | "table"
    | "function"
    | "thread"
    | "userdata"
```


```lua
function type(v: any)
  -> type: "boolean"|"function"|"nil"|"number"|"string"...(+3)
```


---

# typeof


```lua
function typeof(v: any)
  -> string
```


---

# unpack


Returns the elements from the given `list`. This function is equivalent to
```lua
    return list[i], list[i+1], ···, list[j]
```


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-unpack)


```lua
function unpack(list: <T>[], i?: integer, j?: integer)
  -> ...<T>
```


---

# utf8




[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-utf8)



```lua
utf8lib
```


---

# utf8.char


Receives zero or more integers, converts each one to its corresponding UTF-8 byte sequence and returns a string with the concatenation of all these sequences.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-utf8.char)


```lua
function utf8.char(code: integer, ...integer)
  -> string
```


---

# utf8.codepoint


Returns the codepoints (as integers) from all characters in `s` that start between byte position `i` and `j` (both included).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-utf8.codepoint)


```lua
function utf8.codepoint(s: string, i?: integer, j?: integer, lax?: boolean)
  -> code: integer
  2. ...integer
```


---

# utf8.codes


Returns values so that the construction
```lua
for p, c in utf8.codes(s) do
    body
end
```
will iterate over all UTF-8 characters in string s, with p being the position (in bytes) and c the code point of each character. It raises an error if it meets any invalid byte sequence.


[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-utf8.codes)


```lua
function utf8.codes(s: string, lax?: boolean)
  -> fun(s: string, p: integer):integer, integer
```


---

# utf8.len


Returns the number of UTF-8 characters in string `s` that start between positions `i` and `j` (both inclusive).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-utf8.len)


```lua
function utf8.len(s: string, i?: integer, j?: integer, lax?: boolean)
  -> integer?
  2. errpos: integer?
```


---

# utf8.offset


Returns the position (in bytes) where the encoding of the `n`-th character of `s` (counting from position `i`) starts.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-utf8.offset)


```lua
function utf8.offset(s: string, n: integer, i?: integer)
  -> p: integer
```


---

# uuid


```lua
function uuid(template: string)
  -> string
```


---

# vector2

## x


```lua
number
```

## y


```lua
number
```


---

# vector2


```lua
function vector2(x: number, y: number)
  -> vector2
```


---

# vector3

## x


```lua
number
```

## y


```lua
number
```

## z


```lua
number
```


---

# vector3


```lua
function vector3(x: number, y: number, z: number)
  -> vector3
```


---

# vector4

## w


```lua
number
```

## x


```lua
number
```

## y


```lua
number
```

## z


```lua
number
```


---

# vector4


```lua
function vector4(x: number, y: number, z: number, w: number)
  -> vector4
```


---

# version

 fxmanifest resource metadata

 Resource version


```lua
function version(version: string)
```


---

# warn


Emits a warning with a message composed by the concatenation of all its arguments (which should be strings).

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-warn)


```lua
function warn(message: string, ...any)
```


---

# xpcall


Calls function `f` with the given arguments in protected mode with a new message handler.

[View documents](http://www.lua.org/manual/5.4/manual.html#pdf-xpcall)


```lua
function xpcall(f: fun(...any):...unknown, msgh: function, arg1?: any, ...any)
  -> success: boolean
  2. result: any
  3. ...any
```
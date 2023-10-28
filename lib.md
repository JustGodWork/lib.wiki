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
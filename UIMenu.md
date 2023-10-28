# UIMenu

## AddInstructionButton


```lua
(method) UIMenu:AddInstructionButton(button: any)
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

## SetTotalItemsPerPage


```lua
(method) UIMenu:SetTotalItemsPerPage(Value: number)
  -> nil
```

SetTotalItemsPerPage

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

## func


```lua
nil
```

## id


```lua
string
```

## open


```lua
boolean
```

## panels


```lua
nil
```
**Type**: string Markdown.parseText(string inlineText)

Takes a string of inline markdown elements and converts them to markup which can be used in Roblox's rich text engine and HTML.

```lua
local text = Markdown.parseText("*Bold* _Italics_ ~Strike~ `Code`")
print(text) --> <b>Bold</b> <i>Italics</i> <s>Strike</s> <font face="RobotoCode">Code</font>
```
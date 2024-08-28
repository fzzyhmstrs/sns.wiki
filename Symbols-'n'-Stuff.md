# Adding a Symbol to Text
Adding a symbol is a simple process that generally takes one of two forms depending on the symbol desired.

### Keybind
To add one or more keybind symbols:
```
val myKeybinds = SymbolTextContent.of("key.sneak", "key.use")    //provides a MutableText instance with the symbols
val myText = Text.translatable("my.translation.key", myKeybinds) //inserts the symbol text into a lang text
```
Any other method of adding the symbol text, like `append` would also work.

### Symbol
For symbols that aren't keybinds, refer to the `SymbolMap` to find the symbol(s) you want. If you know the symbol string id, you can refer to a symbol with that like above.
```
val symbol = SymbolMap.INFO                                     //the symbol enum constant you want
val mySymbol = SymbolTextContent.of(symbol)                     //provides a MutableText instance with the symbol
val myText = Text.translatable("my.translation.key", mySymbol)  //inserts the symbol text into a lang text
```
Any other method of adding the symbol text, like `append` would also work.

# Adding Symbols to JSON
For 1.21+, SnS integrates directly into `Text` serialization; you can define symbols from JSON just like vanilla mincraft text!

[How to create vanilla text in JSON](https://minecraft.wiki/w/Raw_JSON_text_format)

To create a symbol text component in json, simply use or add a JSON object like so:
```
{
  "ids": [
    "your.symbol.ids.here",
    "keybind.name.also.works"
  ]
}
```

# Requesting new symbols
Symbols 'n' Stuff has a lot of room for new symbols! If you have a project where you want to use SnS, but the symbols you want don't exist yet, open an issue with the symbols you want, why you want them, etc. and I'll see if they are feasible to add! There is no guarantee I'll be able to add them.
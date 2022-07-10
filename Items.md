# Items
Items are found in the `args` tags in blocks.
The args tags follows the pattern
```ts
{
    items: Argument[]
}
```
Arguments follows the pattern
```ts
{
    item: Item,
    slot: number // the slot in the chest it's found in. This means the order of the array `items` is irrelevant.
}
```
## Item
They all follow the pattern
```ts
{
    id:   "bl_tag" | "g_val" | "Bitem" | "Bloc" | "num" | "part" | "pot" | "snd" | "txt" | "var" | "vec",
    data: any
}
```
### Named: Number, Text, and Variables
All these have the name value in common, which dictates what the value/name of the item is
```ts
{
    id: "num" | "txt", // variable is different
    data: {
        name: string  // number doesn't use number since % codes can be used.
    }
}
```
#### Var
Variables have an extra value in data to store the scope.
```ts
{
    id: "var",
    data: {
        name:  string,
        scope: "saved" | "unsaved" | "local" // unsaved is GAME
    }
}
```
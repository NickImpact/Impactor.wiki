When it comes to items with Impactor, this API component aims to serve as a means of creating an easier configuration in regards to creating an item. At its core, Impactor provides the [`ImpactorItemStack`](https://github.com/NickImpact/Impactor/blob/5.0.x/api/src/main/java/net/impactdev/impactor/api/items/ImpactorItemStack.java), which is meant for simple items that carry no additional metadata that change how the item appears. However, this interface was designed to be extended, and as such, we can create custom item stacks that maintain the metadata types we aim to worry about!

***

# Creating an ItemStack
When it comes to creating an ItemStack, we should look into [`ImpactorItemStack`](https://github.com/NickImpact/Impactor/blob/5.0.x/api/src/main/java/net/impactdev/impactor/api/items/ImpactorItemStack.java) for the provided static builder suppliers. For instance, we can create a basic ItemStack starting with the following: `ImpactorItemStack.basic()`. This provides us with the base builder for an item stack, and permits for a set of common metadata fields that can be applied to all items. At its core, Impactor provides support for the following metadata fields:
| Field | Description |
|:-------:|:-------------|
| Title | A custom name that an item stack will use as its display name |
| Lore  | Additional lines of text that can be viewed when hovering over an item stack |
| Quantity | The size of the stack |
| Enchantments | A set of enchantments that are applied to an item stack |
| Damage | The amount of damage applied to a stack (Overridden by Unbreakable) | 
| Unbreakable | States that the item should not receive durability damage |
| Tooltip Flags (`MetaFlag`) | Flags that are capable of hiding specific attributes when hovering over an item stack |

Additionally, you can make use of `ImpactorItemStackBuilder#glow()`, which effectively applies a generic enchantment and the enchantment meta flag to force an item to glow with the enchantment effect, yet not detail the enchantment applied.

## Examples
Below, we detail a few cases of creating an item. These examples will create different types of item stacks, each with their own set of metadata details.

### Diamond
In this example, we will create a diamond with the title of `A colorful diamond!`. Additionally, the title will be styled with the following RGB color: ![#4287f5](https://via.placeholder.com/15/4287f5/4287f5.png) `#4287f5`. Finally, this will apply the enchantment glow effect, yet hide metadata regarding the applied enchantment.
```Java
ImpactorItemStack diamond = ImpactorItemStack.basic()
        .type(ItemTypes.DIAMOND)
        .title(Component.text("A colorful diamond!").color(TextColor.color(0x42, 0x87, 0xf5)))
        .glow()
        .build();
```

### Player Heads / Mod Skulls
In this set of examples, we create a skull for both a player and a skeleton. First, lets see how to create a skeleton skull...
```Java
SkullStack skeleton = ImpactorItemStack.skull()
        .mob(SkullStack.SkullType.SKELETON)
        .title(Component.text("A skeleton skull").color(NamedTextColor.YELLOW))
        .quantity(1)
        .build();
```
Here, we've created a skeleton skull with a yellow display name of "A skeleton skull". The stack, despite the default, is also specified to be a stack size of 1.

Next, lets look at how to create a player skull. When creating a player skull, there's additional functionality outside of specifying just a type of skull. The `SkullStackBuilder#player` comes in two forms. One which accepts a UUID, and another which accepts a string specification, and an additional boolean value that indicates whether it's a player name, or a base64 encoded texture signature. In this particular example, we will create a skull using a username of a player. Additionally, you might notice the use of a method named mini. This is making use of [Kyori's Adventure MiniMessage Library](https://docs.adventure.kyori.net/minimessage/index.html), which is on its path to becoming the replacement standard for text using `&` for color codes.

```Java
SkullStack player = ImpactorItemStack.skull()
        .player("NickImpact", false)
        .title(mini("<gradient:green:blue>NickImpact's Skull"))
        .lore(Lists.newArrayList(mini("<gray>A skull of a really cool guy")))
        .unbreakable()
        .quantity(1)
        .build();
```

***

# Custom Item Stacks
As we can see with the [`SkullStack`](https://github.com/NickImpact/Impactor/blob/5.0.x/api/src/main/java/net/impactdev/impactor/api/items/extensions/SkullStack.java), this type of stack is actually an extension of the `ImpactorItemStack`. It specifies a few additional details about the resulting ItemStack, and is capable of being built just like any other ItemStack.

# Translating an ItemStack
Due to the tie ins with the vanilla game, any `ImpactorItemStack` is capable of being translated in a 1:1 manner into a native Minecraft ItemStack. The method for achieving this is up to the implementation per extension to apply the necessary NBT tags required. Most of this work is done for you via [`AbstractedItemStack`](https://github.com/NickImpact/Impactor/blob/5.0.x/api/src/main/java/net/impactdev/impactor/api/items/AbstractedItemStack.java), which takes care of all the base fields specified in `ImpactorItemStack`. Your custom item stack types should extend this parent to simplify the work load required. For instance, the implementation for a `BookStack` runs this code to apply its set of additional metadata to the Minecraft target:
```Java
@Override
public ItemStack asMinecraftNative() {
    ItemStack stack = super.asMinecraftNative();
    CompoundTag nbt = stack.getOrCreateTag();
    nbt.putString("author", this.author);
    nbt.putInt("generation", this.generation.ordinal());

    int max = this.pages.lastKey();
    ListTag pages = new ListTag();
    for(int i = 1; i <= max; i++) {
        @Nullable Component result = this.pages.get(i);
        pages.add(StringTag.valueOf(GsonComponentSerializer.gson().serialize(
                Optional.ofNullable(result).orElse(Component.empty())
        )));
    }

    nbt.putString("title", "Impactor Generated Book");
    nbt.put("pages", pages);
    return stack;
}
```

With these translated item stacks, you can translate them to platform requirements as necessary. Otherwise, through `PlatformPlayer`, Impactor provides native support for offering a target player an ImpactorItemStack, alleviating the need for you to need to translate the item yourself. However, this method is still provided should the need arise.
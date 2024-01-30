````java
AZItem quartzBlock = new AZItem(new ItemStack(Material.QUARTZ_BLOCK));
quartzBlock.addPacDisplay(new AZItem.PacDisplay()
                .setSprite(DisplaySprite.EMOJI)
                .setSpriteData("\uEEEE\uDBFF\uDF2D")
                .setChilds(new AZItem.PacDisplayChild()
                        .setMaterial(Material.GRASS)
                        .setCount(1)
                        .setPactifyDisplay(new AZItem.PacDisplay()
                                .setSprite(DisplaySprite.EMOJI)
                                .setSpriteData("\uEEEE\uDBFF\uDEE6")
                                .setScale(1.2f)
                                .setZIndex(-1.0f)
                        )
                )
        ).addPacMenu(new AZItem.PacMenu()
                .setBackground(false)
                .setState(MenuState.DISABLED)
        );
event.getPlayer().getInventory().setItem(4, quartzBlock.getItemStack());
````
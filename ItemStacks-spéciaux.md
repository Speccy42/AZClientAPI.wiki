Les propriétés spéciales des ItemStacks sont stockées dans les NBT tags.

***

**Exemple d'utilisation**
````java
import fr.thebatteur.items.AZItem;
import fr.thebatteur.items.handlers.Sprite;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;

public class Exemple {

    private void customItem(Player player) {
        AZItem apple = new AZItem(new ItemStack(Material.APPLE));
        apple.addPacDisplay(new AZItem.PacDisplay().setSprite(Sprite.EMOJI).setSpriteData("\uEEEE\uD83D\uDC41"));

        player.getInventory().setItem(4, apple.getItemStack());
    }

    private void customItem2(Player player) {
        AZItem apple = new AZItem(new ItemStack(Material.APPLE));
        apple.addPacDisplay(new AZItem.PacDisplay()
                .setSprite(Sprite.EMOJI)
                .setSpriteData("\uEEEE\uD83D\uDC41")
                .setChilds(new AZItem.PacDisplayChild()
                        .setMaterial(Material.APPLE)
                        .setCount(1)
                        .setPactifyDisplay(new AZItem.PacDisplay()
                                .setScale(1.2F)
                                .setZIndex(-1.0F))));

        player.getInventory().setItem(4, apple.getItemStack());
    }
}
````
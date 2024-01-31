Pour afficher un inventaire comme un menu, il faut l'ouvrir avec :
- `PacketWindow.openInventory(Player player, Inventory inventory);`

***

**Exemple d'utilisation:**
```java
import fr.speccy.azclientapi.bukkit.packets.PacketWindow;
import org.bukkit.Bukkit;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.Inventory;
import org.bukkit.inventory.ItemStack;

public class Exemple {

    private void openInventory(Player player) {
        Inventory inventory = Bukkit.createInventory(player, 9, "Exemple");
        ItemStack apple = new ItemStack(Material.APPLE);
        inventory.setItem(4, apple);
        
        PacketWindow.openInventory(player, inventory);
    }
}
```

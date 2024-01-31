Pour récupérer une couleur **int** au format `0xAARRGGBB`, vous devez utiliser :
- `AZManager.getColor(String hexColor)`

***

**Exemple d'utilisation**
```java
import fr.speccy.azclientapi.bukkit.AZPlayer;
import org.bukkit.Bukkit;
import org.bukkit.ChatColor;
import org.bukkit.entity.Player;

public class Exemple {

    private void hasLauncher(Player player) {
        // Boolean hasAZLauncher = AZPlayer.hasAZLauncher(player);
        // hasAZLauncher return true/false
        
        Bukkit.broadcastMessage(ChatColor.YELLOW + "Player " + player.getName() + " is "
                + (AZPlayer.hasAZLauncher(player) ? ChatColor.GREEN + "using" : ChatColor.RED + "not using")
                + ChatColor.YELLOW + " the AZ Launcher");
    }
}
```
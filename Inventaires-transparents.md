## Intégration des inventaires transparents
Pour ajouter l'effet de transparence, vous devez ajouter ``PacketWindow.customWindow(player)`` comme dans l'exemple.
#### Exemple d'utilisation
```java
Inventory inv = Bukkit.createInventory(null, 9, "§rExemple");
PacketWindow.customWindow(player)
player.openInventory(inv);
```

Pour afficher un menu transparent, vous devez ajouter `PacketWindow.newWindow(player)` avant de l'ouvrir.

Si vous souhaitez faire un menu sans modification, ouvrez-le normalement sans cet ajout.
### Exemple d'utilisation
```java
Inventory inv = Bukkit.createInventory(null, 9, "Exemple");
PacketWindow.newWindow(player)
player.openInventory(inv);
```

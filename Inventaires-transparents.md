Pour afficher un menu transparent, vous devez ajouter `PacketWindow.newWindow(player)` avant de l'ouvrir.
```java
Inventory inv = Bukkit.createInventory(null, 9, "Exemple");
PacketWindow.newWindow(player)
player.openInventory(inv);
```

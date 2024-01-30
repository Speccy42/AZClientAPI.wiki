Pour afficher un menu transparent, vous devez ajouter `PacketWindow.newWindow(player)` avant de l'ouvrir.

Sans cette ajout, le menu sera affiché sans modification (comme un coffre).
### Exemple d'utilisation
```java
Inventory inv = Bukkit.createInventory(null, 9, "Exemple");
PacketWindow.newWindow(player)
player.openInventory(inv);
```

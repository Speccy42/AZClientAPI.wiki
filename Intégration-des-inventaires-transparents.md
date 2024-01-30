Pour afficher un menu transparent, vous devez ouvrir un inventaire standard et le titre doit contenir `§`
#### Exemple d'inventaire
```java
Inventory inv = Bukkit.createInventory(null, 9, "§rExemple");
player.openInventory(inv);
```
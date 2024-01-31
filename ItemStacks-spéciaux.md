Les propriétés spéciales des ItemStacks sont stockées dans les NBT tags.

***

**Exemple d'utilisation**
````java
import fr.thebatteur.items.AZItem;
import fr.thebatteur.items.handlers.MenuState;
import fr.thebatteur.items.handlers.Sprite;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;

public class Exemple {

    private void customItem1(Player player) {
        int color = AZManager.getColor("#4287f5");
        // color = -12417035 (Blue sword item)

        AZItem iron_sword = new AZItem(new ItemStack(Material.IRON_SWORD));
        iron_sword.addPacDisplay(new AZItem.PacDisplay().setColor(color))
                .addPacRender(new AZItem.PacRender().setColor(color));

        player.getInventory().setItem(4, iron_sword.getItemStack());
    }

    private void customItem2(Player player) {
        AZItem apple = new AZItem(new ItemStack(Material.APPLE));
        apple.addPacDisplay(new AZItem.PacDisplay().setSprite(Sprite.EMOJI).setSpriteData("\uEEEE\uD83D\uDC41"));

        player.getInventory().setItem(4, apple.getItemStack());
    }

    private void customItem3(Player player) {
        AZItem apple = new AZItem(new ItemStack(Material.APPLE));
        apple.addPacDisplay(new AZItem.PacDisplay()
                .setSprite(Sprite.EMOJI)
                .setSpriteData("\uEEEE\uD83D\uDC41")
                .setChilds(new AZItem.PacDisplayChild()
                        .setMaterial(Material.APPLE)
                        .setCount(1)
                        .setPactifyDisplay(new AZItem.PacDisplay()
                                .setScale(1.2F)
                                .setZIndex(-1.0F)
                        )
                )
        ).addPacMenu(new AZItem.PacMenu()
                .setBackground(false)
                .setState(MenuState.DISABLED));

        player.getInventory().setItem(4, apple.getItemStack());
    }
}
````

***

### Documentation des propriétés (par nathan818)
- `PacDisplay` [Compound] - Modifie le rendu des items dans les inventaires (pas in-game)

  - `Sprite` [String] `"PLAY_RIGHT_ARROW"|"PLAY_LEFT_ARROW"|"SERVER_DOWN_ARROW"|"SERVER_UP_ARROW"|"BOOK_NEXT_PAGE"|"BOOK_PREV_PAGE"|"PADLOCK_CLOSE"|"PADLOCK_OPEN"|"WORLD_LENS"|"MAIL"|"MAIL_NEW"|"SIGNAL_RED"|"SIGNAL_GREEN"|"SIGNAL_GRAY"|"BEACON_CHECK"|"BEACON_CROSS"|"EFFECT_MOVESPEED"|"EFFECT_MOVESLOWDOWN"|"EFFECT_DIGSPEED"|"EFFECT_DIGSLOWDOWN"|"EFFECT_DAMAGEBOOST"|"EFFECT_HEAL"|"EFFECT_HARM"|"EFFECT_JUMP"|"EFFECT_CONFUSION"|"EFFECT_REGENERATION"|"EFFECT_RESISTANCE"|"EFFECT_FIRERESISTANCE"|"EFFECT_WATERBREATHING"|"EFFECT_INVISIBILITY"|"EFFECT_BLINDNESS"|"EFFECT_NIGHTVISION"|"EFFECT_HUNGER"|"EFFECT_WEAKNESS"|"EFFECT_POISON"|"EFFECT_WITHER"|"EFFECT_HEALTHBOOST"|"EFFECT_ABSORPTION"|"EFFECT_SATURATION"|"EFFECT_GLOWING"|"EFFECT_LEVITATION"|"EFFECT_LUCK"|"EFFECT_UNLUCK"|"EMOJI"` - Utiliser un sprite qui remplace la texture de l'item
  - `SpriteData` [String] - Si `Sprite="EMOJI"` il s'agit de l'emoji à afficher
  - `Color` [int] - Re-colore la la texture (int au format `0xAARRGGBB`, ex pour du vert pur c'est `0xFF00FF00`, ce qui donne `-16711936`)
  - `TranslatX` [float] - Déplace la texture sur l'axe X
  - `TranslatY` [float] - Déplace la texture sur l'axe Y
  - `Rotation` [float] - Fait tourner la texture
  - `Scale` [float] - Change la taille de la texture (1 = taille normale)
  - `ScaleX` [float] - Change la taille de la texture sur l'axe X (1 = taille normale, seulement si `Scale` n'est pas défini)
  - `ScaleY` [float] - Change la taille de la texture sur l'axe Y (1 = taille normale, seulement si `Scale` n'est pas défini)
  - `ZIndex` [float] - Change l'ordre de rendu de la texture (à n'utiliser que si la texture apparait derrière une autre, etc)
  - `Childs` _Compliqué, ça permet de display plusieurs sprites ou items dans un seul item, voir les exemples_

- `PacRender` [Compound] - Modifie le rendu des items in-game (pas dans les inventaires)

  - `Color` [int] - Re-colore la texture (int au format 0xAARRGGBB)
  - `Scale` [float] - Change la taille (1 = taille normale)

- `PacMenu` [Compound] - Modifier l'affichage de l'item si l'inventaire est un menu
  - `Background` [boolean] - Afficher ou non le background (la texture de "bouton" cliquable)
  - `State` [string] `"DISABLED"|"NORMAL"|"HOVER"|"ACTIVE"` - Modifier l'état de la texture du background

Quelques exemples de commandes pour générer des items avec ces tags:

```
/give @p minecraft:iron_sword 1 0 {PacRender: {Scale: 2, Color: -65536}, PacDisplay: {Rotation: 90, Color: -65536}}
/give @p minecraft:stone 1 0 {PacDisplay: {Sprite: "EMOJI", SpriteData: "😀"}}
/give @p minecraft:​bow 1 0 {PacDisplay: {Childs: [{id: "minecraft:stone", tag: {PacDisplay: {Sprite: "EFFECT_MOVESPEED", Scale: 0.5, TranslatX: 4, TranslatY: 4}}}]}}
```
Le PLSP (Pactify Launcher Simple Protocol) permet de communiquer avec le AZ launcher.

***

# PLSPPacketReset
Annule toutes les modifications faites par les autres packets.
```java
AllPacketReset.reset(Player player)
```

***

# PLSPPacketConfFlag
Permet d'activer ou de désactiver certains comportements.
```java
PacketConfFlag.setFlag(Player player, PLSPConfFlag flag, Boolean enabled)
// Exemple: PacketConfFlag.setFlag(player, PLSPConfFlag.ATTACK_COOLDOWN, false);
```
### Liste des comportements
 * "attack_cooldown" (défaut: on) - Activer/Désactiver le cooldown des attaques.
 * "player_push" (défaut: on) - Activer/Désactiver le fait que les joueurs se poussent entre eux.
 * "large_hitbox" (défaut: off) - Activer/Désactiver les hitboxs larges (comme en 1.8).
 * "sword_blocking" (défaut: off) - Activer/Désactiver la parade avec l'épée (pour que ça fonctionne sur un serveur 1.9 il faudra modifier son code).
 * "hit_and_block" (défaut: off) - Activer/Désactiver le hit-and-block.
 * "old_enchantments" (défaut: off) - Activer/Désactiver l'ancienne interface d'enchantement (comme en 1.8).
 * "pvp_hit_priority" (défaut: off) - Activer/Désactiver le fait de donner la priorité au PVP lors des coups (ex: une entité sera ciblée en priorité plutôt qu'une herbe haute).
 * "see_chunks" (défaut: off) - Activer/Désactiver la vision des chunks (le chunk actuel est plus brillant).
 * "sidebar_scores" (défaut: on) - Activer/Désactiver les scores dans la sidebar du scoreboard (les nombres en rouge).
 * "smooth_experience_bar" (défaut: off) - Activer/Désactiver l'animation lissée de la barre d'expérience.
 * "sort_tab_list_by_names" (défaut: off) - Activer/Désactiver le trie de la tab-list en fonction du display-name des joueurs.

***

# PLSPPacketWorldEnv
Permet de changer l'environnement du monde d'un joueur.
```java
PacketWorldEnv.setWorldEnv(Player player, PLSPWorldEnv env)
// Exemple: PacketWorldEnv.setWorldEnv(player, PLSPWorldEnv.NETHER);
// PLSPWorldEnv.NETHER / PLSPWorldEnv.NORMAL/ PLSPWorldEnv.THE_END
```

***

# PLSPPacketVignette
Permet d'activer la vignette (les contours colorés sur l'écran), avec des couleurs personnalisées.
```java
PacketVignette.setVignette(Player player, Integer red, Integer green, Integer blue)
PacketVignette.resetVignette(Player player)
// Exemple (RGB color): PacketVignette.setVignette(player, 66, 135, 245);
```

***

# PLSPPacketPlayerModel
Permet de changer le modèle d'un joueur (pour l'afficher comme étant un zombie par exemple).
```java
PacketPlayerModel.setPlayerModel(Player player, PLSPPlayerModel entity)
PacketPlayerModel.resetPlayerModel(Player player)
// Exemple: PacketPlayerModel.setPlayerModel(player, PLSPPlayerModel.ZOMBIE);
```

***

# PLSPPacketEntityMeta
Permet de changer certaines metadata des entités (scale, tags, opacity).
## Scale (Taille du joueur)
  Pour changer la taille d'un joueur (Hitbox et item en main pris en charge).
  ```java
  PacketEntityMeta.setPlayerScale(Player player, Float BboxH, Float BboxW, Float RenderD, Float RenderH, Float RenderW, Boolean ScaleItems)
  PacketEntityMeta.resetPlayerScale(Player player)
  // Exemple: PacketEntityMeta.setPlayerScale(player, 2.0F, 2.0F, 2.0F, 2.0F, 2.0F, true);
  ```
## Opacity (Opacité du joueur)
  Pour changer l'opacité d'un joueur.
  ```java
  PacketEntityMeta.setPlayerOpacity(Player player, Float opacity)
  PacketEntityMeta.setNameTagOpacity(Player player, Float opacity)
  PacketEntityMeta.setSneakNameTagOpacity(Player player, Float opacity)
  // Exemple: PacketEntityMeta.setPlayerOpacity(player, -1.0F);

  PacketEntityMeta.resetPlayerOpacity(Player player)
  PacketEntityMeta.resetNameTagOpacity(Player player)
  PacketEntityMeta.resetSneakNameTagOpacity(Player player)
  ```
## Tags
  Pour personnaliser les tags au dessus de la tête du joueur.
  ```java
  PacketEntityMeta.setNameTag(Player player, String tag) // Nom du joueur
  PacketEntityMeta.setSubTag(Player player, String tag) // En dessous du nom
  PacketEntityMeta.setSupTag(Player player, String tag) // Au-dessus du nom
  ```
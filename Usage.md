Welcome! This page will explain how to create a morph, using the mod's SampleMorph for reference.

## Quick

If you're in a rush to implement, all you need to do is implement a class that inherits `Morph`, define your morph through the hooks in the class, then wherever you want, set `somePlayer.ToggleMorph(new YourMorph());`, and you should be good to go!

# Morph

If you have some time, I'll go through and explain each step needed to create a morph.

### Basic Setup

Minimally, all that's required for a morph is as follows: 

```cs
public class MyMorph : Morph 
{
}
```

The most important things a morph allows are twofold; custom visuals, and hitbox modification. So,

### Hitboxes

```cs
public override bool ModifyHitbox(Player player, out Point16 size)
{
    size = new Point16(16, 16);
    return true;
}
```

Hitbox modification is easy and direct. `size` controls the hitbox size, and the return value controls if the updated hitbox code is run. This method *does nothing* when false is returned! Otherwise, the hitbox can be an arbitrary size, but note that dynamic sizes may need adjustment to not clip into tiles. 

In the example above, the player is always 16x16 pixels hitbox - the size of a tile.

### Custom Visuals

Morph offers the `HideDefaultPlayer` property to hide all draw layers automatically - this can be used in tandem with `SetDrawLayers(List<DrawData> oldDrawData, ref PlayerDrawSet drawInfo)` to hide/add layers while ignoring vanilla/other mod layers. 

This is the code ExampleMorph uses to mimic a simple dirt block sprite:

```cs
public override void SetDrawLayers(List<DrawData> oldDrawData, ref PlayerDrawSet drawInfo)
{
    PlayerDrawLayers.MountBack.DrawWithTransformationAndChildren(ref drawInfo);
    ModContent.GetInstance<SampleMorphDrawLayer>().DrawWithTransformationAndChildren(ref drawInfo);
    PlayerDrawLayers.MountFront.DrawWithTransformationAndChildren(ref drawInfo);
}
```

In short, draws the back of the mount (if any), the morph layer, and the front of the mount.

If desired, vanilla draw layers can also be preserved with the `PreClearDrawCache(ref PlayerDrawSet drawInfo)` hook - return a list of layers to be kept.

### Useful Hooks

The following three hooks are not needed, but are often useful for functionality:

```cs
public override void Update(Player player)

public override void OnMorph(Player player)

public override void OnUnmorph(Player player)
```

Update runs for any player that is currently morphed, every frame.

OnMorph runs when the morph activates, and can be used for visual effects. OnUnmorph is the same, but when exiting the morph.

### Networking

Some morphs require networking to be used to sync certain items. For example, your morph determines a random NPC to clone the visuals of.

The following methods work the same as ModProjectile or ModNPC.Send/RecieveExtraAI, so:

```cs
public virtual void NetSend(BinaryWriter writer) 
{ 
    writer.Write((short)NPCType);
}

public virtual void NetRecieve(BinaryReader reader)
{
    NPCType = reader.ReadInt16();
}
```

This code would make sure the field NPCType is consistent between clients.

NetSend is always run on the morphed player, and NetRecieve is run by the server and then remote clients.

# GlobalMorph

GlobalMorph allows modification of morphs on a global scale, much like GlobalProjectile or GlobalNPC.

Each of OnMorph, OnUnmorph, ModifyDrawInfo, and ModifyHitbox can be hooked into through GlobalMorph. All but the final hook are straightforward.

For ModifyHitbox, if the Morph's own ModifyHitbox initially returns true, all global ModifyHitbox hooks will run until one of the globals returns false. This allows morph resizing to be forced off.
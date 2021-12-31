FeatherLib's `Util` file has many helper methods to ease mod development.

## Util.registerSound

`registerSound(ID id)` does most of the work to add a sound into the game. You provide an ID and it **registers** and **returns** a SoundEvent to be used.

---

## initArrow

`Util.initArrow(Item arrow, Potion potion, Vec3d pos, float speed, Vec3d direction, PersistentProjectileEntity.PickupPermission pickupPermission, World world)` is a great tool for easily spawning arrows into the world. It handles all of the unnecessary extra steps so you can create an `ArrowEntity` in a single line.

---
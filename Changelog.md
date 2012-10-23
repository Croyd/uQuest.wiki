2.6.1
 * Added - New Quest Type Dye.
 * Added - Modified fill bucket Objective for Milking a Mooshroom for Mushroom Soup
   - Note: Objective_ID would be soup.

2.5.3
 * Fixed - A few quests in the Quests.yml
 * Fixed - Log block checks now work with sideways blocks too.

2.5.2
 * Added - New Quest Type Enchant.
 * Fixed - Quests not checking durability correctly.
 * Fixed - Quests not recognizing some blocks that are placed.

2.4.0
 * Added - Quests will send a message to a player when they damage, break, destroy, place, or kill.
  - Example: break a block and it will say Block Destroyed 1/10
 * Added - You can now make kill quests with a players's name *Must be exact in capitalization.*
 * Added - Should be able to use all creatures up to Minecraft 1.3.2
 * Added - New Quest Type Shear for shearing sheep quests.
 * Added - New Quest Type Fish for fishing.
 * Added - New Quest Type Bucket_Fill for filling buckets.
 * Added - New Quest Type Plant for planting seeds.
 * Added - New Quest Type Till for tilling grass and dirt.
 * Added - New Quest Type Switch for switching levers, buttons, wooden doors, and trap doors.
 * Fixed - Gather, Block Break, Block Damage, and Block Place Quests now recognize durability of an item.  
  - Should be able to use all items now.
 * Fixed - Quest info will no longer show more then what you need for a quest.
  - Example: Sheep Killed 20/10 will now show Sheep Killed 10/10 and no more.
 * Fixed - Quests objectives now multiply with Quest Levels.
 * Fixed - kill quests now recognize Slimes, Magmacubes, and EnderDragon
 * Fixed - Questioner was conflicting with /q so set it up to just not have /q if there is a coflict and made help reflect that.
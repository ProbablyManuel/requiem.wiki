Each and every record added by Requiem should have the prefix `REQ_`. Records that are used or distributed by the Reqtificator should have the prefix `RFTI_` instead.

Special Prefixes (all records)
==============================

| Record description | EditorID | Examples |
| --- | --- | --- |
| records used solely for maintaining backwards compatibility, will be deleted in next breaking release | REQ\_DEPRECATED | RFTI\_DEPRECATED\_AlreadyReqtified |
| records used solely for maintaining backwards compatibility, still in use and may not be deleted | REQ\_LEGACY | REQ\_LEGACY\_MageArmor50 |
| vanilla records that are completely unused in requiem | REQ\_NULL | REQ\_NULL\_AgileDefender40 |

Ingestible (ALCH records)
=========================

| Record description | EditorID | Examples |
| --- | --- | --- |
| drink | REQ\_Drink\_\<name\> | REQ\_Drink\_Ale |
| food | REQ\_Food\_\<name\> | REQ\_Food\_CookedMeat |
| poison | REQ\_Poison\_\<effect\>[\<tier\>] | REQ\_Poison\_DamageHealth01 |
| potion | REQ\_Potion\_\<effect\>[\<tier\>] | REQ\_Potion\_RestoreHealth01 |

Ammunition (AMMO records)
=========================

| Record description | EditorID | Examples |
| --- | --- | --- |
| Standard ammo | REQ\_\<type\>\_\<set\> | REQ\_Arrow\_Iron<br /> REQ\_Bolt\_Ebony
| Enchanted ammo | REQ\_Ench\_\<type\>\_\<set\>\_\<enchantment\> | REQ\_Ench\_Arrow\_Iron\_Fire
| Non-playable ammo | REQ\_NP\_\<type\>\_\<set\> | REQ\_NP\_Arrow\_Daedric
| Non-playable ammo used by a creature | REQ\_Creature\_\<type\>\_\<creature\> | REQ\_Creature\_Bolt\_DwarvenSphere

Armor, Clothing and Jewelry (ARMO records)
==========================================

| Record description | EditorID | Examples |
| --- | --- | --- |
| standard armor or clothing | REQ\_\<type\>\_\<set\>\_\<slot\> | REQ\_Cloth\_Jester\_Head<br />REQ\_Heavy\_Ebony\_Body<br />REQ\_Heavy\_Dragonplate\_Shield<br />REQ\_Light\_Forsworn\_Feet<br />REQ\_Light\_Hide\_Hands |
| standard jewelry | REQ\_\<slot\>\_\<set\> | REQ\_Circlet\_SilverMoonstone<br />REQ\_Amulet\_AncientNord<br />REQ\_Ring\_Gold |
| (generic) enchanted version of a standard armor or clothing | REQ\_Ench\_\<type\>\_\<set\>\_\<slot\>\_\<enchantment\>[\<tier\>] | REQ\_Ench\_Heavy\_Ebony\_Body\_Alteration3 |
| (generic) enchanted version of standard jewelry | REQ\_Ench\_\<slot\>\_\<set\>\_\<enchantment\>[\<tier\>] | REQ\_Ench\_Ring\_Silver\_Illumination |
| unique variant of a standard armor or clothing | REQ\_Var\_\<type\>\_\<set\>\_\<slot\>\_\<name\> | REQ\_Var\_Cloth\_Jester\_Head\_Cicero<br />REQ\_Var\_Heavy\_Ebony\_Body\_Irileth<br />REQ\_Var\_Light\_Forsworn\_Feet\_OldGods |
| unique variant of standard jewelry | REQ\_Var\_\<slot\>\_\<set\>\_\<name\> | REQ\_Var\_Circlet\_SilverMoonstone\_MG04Reward<br />REQ\_Var\_Amulet\_AncientNord\_Saarthal<br />REQ\_Var\_Ring\_Gold\_Asgeir |
| non-playable version of a standard armor or clothing | REQ\_NP\_\<type\>\_\<set\>\_\<slot\> | REQ\_NP\_Heavy\_Dragonplate\_Shield<br />REQ\_NP\_Light\_Hide\_Hands |
| non-playable version of standard jewelry | REQ\_NP\_\<slot\>\_\<set\>\_\<name\> | REQ\_NP\_Amulet\_AmuletOfArticulation |
| artifact | REQ\_Artifact\_\<name\> | REQ\_Artifact\_AetherialCrown |
| creature armor or skin | REQ\_Creature\_\<creature\>\_\<name\> | REQ\_Creature\_VampireLord\_Ornament |
| saddle | REQ\_Saddle\_\<set\> | REQ\_Saddle\_Daedric |

Constructible objects (COBJ records)
====================================

| Record description | EditorID | Examples |
| --- | --- | --- |
| items crafted at the Aetherium Forge | REQ\_AetheriumForge\_\<item\> | REQ\_AetheriumForge\_Artifact\_AetherialCrown |
| items crafted at a cook pot | REQ\_Cook_\<item\> | REQ\_Cook\_Food\_CookedMeat<br />REQ\_Cook\_SoulGem\_Tomato\_Petty |
| items crafted at a staff enchanter | REQ\_Ench\_\<item\> | REQ\_Ench\_Staff\_Alteration\_Magelight |
| items crafted at a forge | REQ\_Forge_\<item\> | REQ\_Forge\_Amulet\_Gold<br />REQ\_Forge\_Arrow\_Daedric<br />REQ\_Forge\_Bolt\_Silver<br />REQ\_Forge\_Circlet\_CopperMoonstone<br />REQ\_Forge\_Heavy\_Dragonplate\_Body<br />REQ\_Forge\_Light\_Glass\_Body<br />REQ\_Forge\_Ring\_BoneHawk<br />REQ\_Forge\_Special\_WoodcuttersAxe<br />REQ\_Forge\_Staff\_Daedric\_InfernalFlames<br />REQ\_Forge\_Weapon\_Iron\_Sword<br /> |
| items crafted at a mill | REQ\_Mill\_\<item\> | REQ\_Mill\_Food\_Flour |
| items crafted at a oven | REQ\_Oven\_\<item\> | REQ\_Oven\_Food\_DumplingApple |
| items crafted or broken down at a tanning rack | REQ\_Rack\_\<item\> | REQ\_Rack\_Hide\_Cow<br />REQ\_Rack\_Light\_Fur\_Body<br />REQ\_Rack\_Potion\_HealingPoultice |
| items crafted at the Skyforge | REQ\_Skyforge\_\<item\> | REQ\_Skyforge\_Weapon\_NordHero\_Battleaxe |
| items crafted or broken down at a smelter | REQ\_Smelter\_\<item\> | REQ\_Smelter\_DwarvenScrapMetal<br />REQ\_Smelter\_Light\_Elven\_Body<br />REQ\_Smelter\_OreSilver<br />REQ\_Smelter\_SoulGemBlack<br />REQ\_Smelter\_Throwable\_PowderFire<br />REQ\_Smelter\_Weapon\_Steel\_Warhammer<br /> |
| armors and weapons tempered | REQ\_Temper\_\<item\> | REQ\_Temper\_Artifact\_AetherialShield<br />REQ\_Temper\_Heavy\_AncientNord\_Body<br />REQ\_Temper\_Light\_Elven\_Body<br />REQ\_Temper\_Special\_Pickaxe<br />REQ\_Temper\_Var\_Light\_Shrouded\_Hands\_Tumblerbane<br />REQ\_Temper\_Weapon\_Wood\_Crossbow |

Container (CONT records)
========================

| Record description | EditorID | Examples |
| --- | --- | --- |
| merchant chests, in case of name clashes shop name/owner should be used instead of location | REQ\_VendorChest\_<shop type>\_\<location\> | REQ\_VendorChest\_Apothecary\_Markarth<br />REQ\_VendorChest\_General\_Riften<br />REQ\_VendorChest\_General\_BrandShei |

Leveled Item (LVLI records)
===========================

| Record description | EditorID | Examples |
| --- | --- | --- |
| generic weapons | REQ\_LI\_\<use\>\_Weapon_\<type\> | REQ\_LI\_Loot\_Weapon\_Mace<br />REQ\_LI\_Blacksmith\_Weapon\_Bow<br />REQ\_LI\_Town\_Weapon\_1H |
| generic armors | REQ\_LI\_\<use\>\_\<type\>\_\<slot\> | REQ\_LI\_Best\_Heavy\_Body<br />REQ\_LI\_Special\_Light\_Hands<br /> |
| quest rewards | REQ\_LI\_Reward\_Quest\_\<quest\> | REQ\_LI\_Reward\_Quest\_StokingTheFlames |

Magic Effect (MGEF records)
===========================

| Record description | EditorID | Example |
| --- | --- | --- |
| magic effect used by a standard spell that is cast by the player or NPCs | REQ\_\<skill\>\<tier\>\_\<spell\>\_\<effect\> | REQ\_Destruction3\_Fireball\_FireDamage |
| magic effect used by different standard spells | REQ\_\<skill\>X\_\<source\>\_\<effect\> | REQ\_AlterationX\_ImprovedMageArmor\_FortifyArmorRating<br />REQ\_ConjurationX\_RaiseDead\_Disintegrate |
| magic effect used by a hidden spell that provides functionality for a standard spell | REQ\_\<skill\>\_\<spell\>\_\<effect\> | REQ\_Conjuration\_SpiritSteed\_Etherealize<br />REQ\_Destruction\_FlameCloak\_FireDamage|

Actors (NPC\_ records)
======================

| Record description | EditorID | Example |
| --- | --- | --- |
| template for other bandit records, not functional on its own | REQ\_Bandit\_Template\_\<class\> | REQ\_Bandit\_Template\_AxeShield\_01 |
| generic bandit, functional on its own | REQ\_Bandit\_Generic\_\<class\> | REQ\_Bandit\_Generic\_1H |
| bandit with custom AI data to only attack when enemies come too close | REQ\_Bandit\_Aggro<Warn/Attack Distance>\_\<class\> | REQ\_Bandit\_Aggro1024\_Melee |
| bandit with custom AI data, AI packages and scripts to ambush the player | REQ\_Bandit\_Ambush\_\<class\> | REQ\_Bandit\_Ambush\_Missile |
| bandit with custom AI packages to guard something | REQ\_Bandit\_Guard\_\<class\> | REQ\_Bandit\_Guard\_2H |
| bandit with a custom combat override package list | REQ\_Bandit\_HoldPosition\_\<class\>\_\<package\> | REQ\_Bandit\_HoldPosition\_Missile\_CurrentLoc256 |
| bandit with custom properties for a specific location | REQ\_Bandit\_Loc\_\<location\>\_<use case> | REQ\_Bandit\_Loc\_DaintySload\_1H<br />REQ\_Bandit\_Loc\_ValtheimTowers\_Elsi<br />REQ\_Bandit\_Loc\_WhiteRiverWatch\_Alarm1 |
| look template for ActorVariants | REQ\_LookTemplate\_<vanilla EditorID> | REQ\_LookTemplate\_EncBandit01MagicArgonianM |

Perks (PERK records)
====================

| Record description | EditorID | Examples |
| --- | --- | --- |
| standard perks that can be picked by leveling up | REQ\_\<skill\>\_\<perk\> | REQ\_Destruction\_FrostMastery |
| perks that mimic inherent (racial) abilities which cannot be modelled as constant spells | REQ\_Trait\_\<creature\> | REQ\_Trait\_Ghost |
| perks that provide functionality for abilities that cannot be modelled as magic effects | REQ\_Ability\_\<ability\>\_\<effect\> | REQ\_Ability\_BendTheLawOfFirsts\_AllowTwoEnchantments |
| perks that provide functionality for potions that cannot be modelled as magic effects | REQ\_Alch\_\<potion\>\_\<effect\> |     |
| perks that provide functionality for enchantments that cannot be modelled as magic effects | REQ\_Ench\_\<ench\>\_\<effect\> | REQ\_Ench\_Soulreaping\_ReducedHealing |
| perks that provide functionality for food that cannot be modelled as magic effects | REQ\_Food\_\<food\>\_\<effect\> |     |
| perks that provide functionality for powers that cannot be modelled as magic effects | REQ\_Power\_\<power\>\_\<effect\> | REQ\_Power\_OrcBerserk\_DamageBonuses |
| perks that provide functionality for scrolls that cannot be modelled as magic effects | REQ\_Scroll\_\<scroll\>\_\<effect\> | REQ\_Scroll\_SoulGemEvocation\_NoXPGain |
| perks that provide functionality for spells that cannot be modelled as magic effects | REQ\_Spell\_\<spell\>\_\<effect\> | REQ\_Spell\_FeatherFalling\_NoFallingDamage |
| perks that are attached to the player record | REQ\_Player\_\<feature\> | REQ\_Player\_AllowShouting |
| perks that are distributed by the Reqtificator to all NPCs and the player | RFTI\_All\_\<feature\> | RFTI\_All\_ActorValueModifier |
| perks that are distributed by the Reqtificator to all NPCs but not the player | RFTI\_NPC\_\<feature\> |     |
| perks that are distributed by the Reqtificator to the player | RFTI\_Player\_\<feature\> | RFTI\_Player\_ExperienceAdjustment |

Spells (SPEL records)
=====================

| Record description | EditorID | Examples |
| --- | --- | --- |
| standard spell that is cast by the player or NPCs | REQ\_\<skill\>\<tier\>\_\<name\> | REQ\_Conjuration1\_BoundSword |
| hidden spell that provides functionality for a standard spell | REQ\_\<skill\>[\_\<name\>]\_\<effect\> | REQ\_Illusion\_BlackoutEffect |
| spell that implements a unique material bonus | REQ\_ArmorBonus\_\<type\>\_\<set\> | REQ\_ArmorBonus\_Heavy\_SteelPlate |
| spell that is applied by a physical attack (bash attack, bull rush, combat hit) | REQ\_Attack\_\<type\>\_\<source\> | REQ\_Attack\_CombatHit\_FalmerPoison |
| spell that is applied by a shrine | REQ\_Blessing\_\<divine\> | REQ\_Blessing\_Aedra\_Akatosh |
| spell is applied as a quest reward | REQ\_Boon\_\<boon\> | REQ\_Boon\_AgentOfDibella |
| spell that is applied by a cloak effect | REQ\_Cloak\_\<source\> | REQ\_Cloak\_FlameCloak |
| spell that is cast by a creature | REQ\_Creature\_\<creature\>\_\<name\> | REQ\_Creature\_AtronachFlame\_Firebolt |
| disease | REQ\_Disease\_\<source\>\_\<disease\> | REQ\_Disease\_Attack\_Ataxia |
| spell that provides functionality for an enchantment | REQ\_Ench\_\<item\>\_\<effect\> | REQ\_Ench\_Dawnbreaker\_MeridiasMalediction |
| spell that is applied as equip ability by another magic effect | REQ\_EquipAbility\_\<source\> | REQ\_EquipAbility\_NotchedPickaxe |
| spell that is applied by a hazard | REQ\_HazardSpell\_\<source\> | REQ\_HazardSpell\_ArcaneResonance | 
| spell that is applied to the player when hit | REQ\_Impact\_\<effect\> | REQ\_Impact\_1HMagicka |
| spell that provides functionality for a perk that cannot be modelled as perk entry | REQ\_Perk\_\<skill\>\_\<perk\> | REQ\_Perk\_Alchemy\_AlchemicalIntellect |
| spell that is applied by a Apply Reanimate Spell perk entry | REQ\_ReanimateSpell\_\<source\> | REQ\_ReanimateSpell\_DarkInfusion |
| spell that is applied by a creature’s shout | REQ\_Shout\_\<creature\>\_\<name\> | REQ\_Shout\_Centurion\_SteamBreath |
| spell that is applied by a Dragonborn’s shout | REQ\_Shout\_Thuum\_\<name\>\<tier\> | REQ\_Shout\_Thuum\_AuraWhisper1 |
| spell that is applied by a Apply Sneaking Spell perk entry  | REQ\_SneakingSpell\_\<spell\> | REQ\_SneakingSpell\_ShadowcloakOfNocturnal |
| spell that is applied by a standing stone | REQ\_StandingStone\_\<stone\> | REQ\_StandingStone\_Mage |
| spell that models physical exertion | REQ\_Stress\_\<action\> | REQ\_Stress\_Attacking |
| ability that represents a creature’s or actor’s inherent traits | REQ\_Trait\_\<trait\> | REQ\_Trait\_Dragon\_FearAura |
| spell that is applied by a trap | REQ\_Trap\_\<effect\>\<tier\> | REQ\_Trap\_Fireball1 |
| spell that belongs to vampirism | REQ\_Vampire\_\<spell\> | REQ\_Vampire\_ChampionOfTheNight |
| spell that belongs to the vampire lord form | REQ\_VampireLord\_\<spell\> | REQ\_VampireLord\_Change |
| spell that belongs to the werewolf form | REQ\_Werewolf\_\<spell\> | REQ\_Werewolf\_HumanForm |
| spell that is distributed by the Reqtificator to all NPCs and the player | RFTI\_All\_\<feature\> | RFTI\_All\_BaseAttackSpeed
| spell that is distributed by the Reqtificator to the player | RFTI\_Player\_\<feature\> | RFTI\_Player\_BagOfHolding |
| spell that is distributed by the Reqtificator to all NPCs but not the player | RFTI\_NPC\_\<feature\> | RFTI\_NPC\_PersistentSpellRescaling |

Weapon (WEAP records)
=====================

| Record description | EditorID | Examples |
| --- | --- | --- |
| standard weapon | REQ\_Weapon\_\<set\>\_\<type\> | REQ\_Weapon\_Iron\_WarAxe |
| enchanted version of a standard weapon | REQ\_Ench\_Weapon\_\<set\>\_\<type\>\_\<enchantment\> | REQ\_Ench\_Weapon\_Iron\_WarAxe\_Fire1 |
| unique variant of a standard weapon | REQ\_Var\_Weapon\_\<set\>\_\<type\>\_\<name\> | REQ\_Var\_Weapon\_Glass\_Greatsword\_Grimsever |
| non-playable version of a standard weapon | REQ\_NP\_Weapon\_\<set\>\_\<type\> | REQ\_NP\_Weapon\_Daedric\_Battleaxe |
| standard magic staff | REQ\_Staff\_\<set\>\_\<enchantment\> | REQ\_Staff\_Alteration\_Magelight<br />REQ\_Staff\_Falmer\_LightningBolt |
| artifact | REQ\_Artifact\_\<name\> | REQ\_Artifact\_HalldirsStaff<br />REQ\_Artifact\_Dawnbreaker |
| non-playable artifact | REQ\_NP\_Artifact\_\<name\> | REQ\_NP\_Artifact\_Keening |
| non-playable weapon used by a creature | REQ\_Creature\_\<creature\>\_\<type\> | REQ\_Creature\_Giant\_Club |
| weapon that is none of the above | REQ\_Special\_\<type\> | REQ\_Special\_Pickaxe<br />REQ\_Special\_Staff\_SpiderControlRod |
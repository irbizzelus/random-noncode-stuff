[Link to the ModWorkshop page.](https://modworkshop.net/mod/39854)

[Link to the latest Patch Notes.](https://github.com/irbizzelus/Gilza/releases)

[Link to the General/Skill Info page.](https://github.com/irbizzelus/random-noncode-stuff/blob/main/Gilza%20txts/General_and_Skills.md)

[Link to the Weapons Info page.](https://github.com/irbizzelus/random-noncode-stuff/blob/main/Gilza%20txts/Weapons.md)

<p align="right"> Use this icon to select the perk you are interested in: <img width="286" height="71"  src="https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/main/Gilza_pics/headings_icon.png"> </p>

Stats are updated for Gilza version: 3.0

# General info:

Gilza's CUSTOM perk decks can be found closer to the bottom of the page, right before Copycat, because Copycat now has new cards from those perks.

### Gilza rebalance changes
Here are the most important aspects of Gilza's rebalance which you need to know before going through most of the perk updates bellow:
1) Melee damage is now applied as a % of enemy's total health per hit, so a 35 damage melee kills an enemy in 3 hits. Some enemies, like Bulldozers and Bosses, have resistance to melee-%-damage and will take less damage.
2) Damage resistance is now combined additively instead of multiplicatively. This affects all damage resistance skills in the game, effectively buffing this statistic, especially if you decide to stack multiple DR skills. Maximum possible damage resistance is set to 60% for Death Wish and lower difficulties, and 75% for Death Sentence. Example: if you have two 30% damage resistance skills, in vanilla they would give you 100% * 0.7 * 0.7 = 49%, so 51% total damage resistance, while Gilza would allow for full 60% total damage resistance in this case.
3) "Underdog" skill activation trigger is now different. In vanilla this skill is based on enemies that are currently hostile to you, but with Gilza this check was replaced with a LOS (line-of-sight) check between you and the enemy, making this skill more consistent for Online play. In addition, instead of activating for 7 seconds, then having a 1 (or more) second cooldown before activating the 7 second buff again, this skill will now endlessly re-activate itself, as long as you have required amount of enemies within your LOS. Lingering duration was reduced to 5 seconds to compensate new activation. This skill's activation trigger is used in following perks: Crew Chief, Infiltrator and Sociopath.

### Perk information structure
Most perk decks noted bellow will follow this format:
1) Perk name (rebalance scale) - rebalance scale ranges from 0 to 5 to highlight how different the perk deck is from it's vanilla self. Keep in mind that all perk decks, even those at 5/5, were updated while trying to keep their theme/bonuses relatively similar to original idea/purpose/theme of the perk deck, at the very least in my subjective opinion.
    * 0 - no changes
	* 1 - only numerical changes
	* 2 - number tweaks + a few minor, mostly QOL, improvements
	* 3 - minor tweaks to some functionality
	* 4 - major tweaks to functionality, without significantly affecting the gameplay loop
	* 5 - a full "rework". this is mostly reserved for perks that might actually have completely new gameplay loop relative to themselves in vanilla.
2) Screenshot of in-game description - to know what's changed.
3) Changes summary - sum up changes and (most of the time) explain reasons behind them.
4) Build(s) to try - includes recommended skills and at least 1 build to try, in case you don't feel like figuring out a new build, due to how many changes this mod has made as a whole. Builds themselves are _usually_ targeted towards Death Sentence difficulty breakpoints, but are not optimized for DS in terms of always using the best-in-slot skills, because otherwise all builds would be way too similar to each other and not include all the new fun options. Some builds may be specified to be only viable for certain difficulties. Note that builds don't go in depth on every equipped skill, so check what skills you have after equipping them. Link to the build includes skill allocation, armor, deployable and throwable recommendations.

| Some perk cards have received updates for their descriptions. How different they are depends on severity of misinformation/inaccuracy that vanilla perk description might have had. For the most part, changes are limited to clearing up potential confusion, but sometimes they can also give you more information on how certain aspects of skill actually function. For example, this is how 9th Crew Chief card was re-written. This card works exactly as it does in vanilla, but now it allows you to understand it's mechanics a little better. |
| -------- |
|   ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/New_loc_example_perk.png) |

# Neutral/Global cards (4/5):

Cards that every perk deck has.

|  | Updated cards - 2, 4, 6, 8 |
| -------- | -------- |
|  Vanilla | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Neutral_perk_cards_vanilla.png)  |
|  Gilza | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Neutral_perk_cards.png)  |

### Changes Summary
- Moved some bonuses between cards
- Removed 35% ammo pick up bonus, headshot damage bonus and a random 5% damage increase to make overall balancing easier
- Added movement speed and loot bag throwing power bonuses from vanilla "Parkour" and "Transporter" skills. Those skills were adjusted to compensate.
- Added ability to pick up throwables without investing into "Fully Loaded" skill, since throwables are not extremely effective otherwise. The pick up itself depends on the chosen throwable and requires a certain amount of ammo box pickups, instead of being RNG dependant like vanilla Fully Loaded skill, making balancing easier.  

-----

# Crew Chief (2/5):

| Vanilla (3rd card) | Gilza (3rd card) |
| -------- | -------- |
|  ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Crew_Chief_vanilla.png)  | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Crew_Chief.png)  |


### Changes Summary
Adjusted the 3rd card to provide shouting range bonus to both basic and aced version of "Inspire" because vanilla description describes the buff as "shouting distance", even though it only affects intimidations and enemy highlights. In addition, this deck is indirectly buffed by the damage resistance changes and new "Underdog" skill trigger. Build variety may have improved slightly, but gameplay is overall untouched.

### Build(s) to try
Recommended skills: "Bullseye", ICTV armor, "Inspire", "Hostage Taker" or First Aid Kits for health upkeep.

#### Basic Sniper
https://pd2builder.netlify.app/?s=1G6FgF00gF0-9010-6100&p=0&a=6&t=4&d=3  
This is meant to be something that is close to home for the Sniper Crewchief build in vanilla, though with Gilza's gameplay loop you will be relying on your secondary and melee a lot more. But hey, at least sniping is a lot easier as you only need to aim for the body.  

Remaining 2 extra skill can be used for either basic "Designated Marksman" or "Die Hard", depends on if you want extra zoom levels from DM, if not just run "Die Hard" for interaction damage resist. Aced "Agressive Reload" can be swapped for aced "Ammo Efficiency" if you are planning to go for headshots more than bodyshots, if you opt in for lower damaging snipers.    

Loadout to use:  
950+ damage class sniper rifle primary with either a secondary sniper, or a 250+ damage class SMG, toggled to single fire mode to get value from the sharpshooter skill tree, while keeping full-auto against bulldozers. Flashbangs can be replaced with zapper grenades, on lengthier heist. Any melee of your choice.

-----

# Muscle (1/5):

| Vanilla (9th card) | Gilza (9th card) |
| -------- | -------- |
|  ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Muscle_vanilla.png) | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Muscle.png)   |

### Changes Summary
Increased self-healing while playing on DS difficulty. This deck is already pretty decent, but it's drastic change in effectiveness between DW and DS is a bit too much.

### Build(s) to try
Recommended skills: "Bullseye", "Hostage Taker" and/or First Aid Kits for health regen, "Partners in Crime" for more health, "Up You Go" for more health after being revived.

#### Semi-support
https://pd2builder.netlify.app/?s=wlgF0-4d0qB1a0-610-5g300&p=1&a=3&t=4&d=50
A not so kill heavy focused build. Utilize panic bonuses from basic "Stockholm Syndrome" and the perk's unsilenced firearms bonus to deal with larger enemy groups. Secondary saw is an option you could use if a heist requres it, but normally you'd have a proper secondary, as saw skills were used mostly to get to "Fully Loaded". "Combat Medic" and basic "Swan Song" should allow you to get away with extremely agressive revives.

Use remaining skill points on accuracy or other minor skills. If you are not confident in your own survival, you can drop aced "Combat Medic" and combining that with remaining points get aced version of "Stockholm Syndrome" to get out of custody if you ever get there. 
 
Loadout to use:  
Preferred combo: Any 250 or lower damaging assault rifle. Can use a 450 as well, "Fully Loaded" allows for them to also work well on smaller maps, but be careful (accurate) with those. You could also use shotguns with default ammunition, or really any weapon you want, as this build has nothing weapon specific. Secondary - saw if heist requires it, otherwise any secondary you'd want. Preferably use combination of weapons that have some form of anti-shield, like underbarrel or normal launchers, AP ammo, etc. Alterantively you could use grenades to deal with shields, since you have fully loaded and have a lot of nades, but that's not adviced for DS difficulty specifically, as you are better off dealing with shields from range. Any melee of your choice.

-----

# Armorer (0/5):

### Changes Summary
This perk is perfectly fine and does not require any changes, the only reason it's even mentioned here was to avoid questions like "why no armorer here?"

### Build(s) to try
Recommended skills: on Death Sentence difficulty either run ICTV, or run CTV with "Frenzy" aced for armor breakpoints. Otherwise "Bullseye" and armor are the only things you need.

#### Jack of all trades
https://pd2builder.netlify.app/?s=090-4xkkFg1380-6d0-6h0d&p=2&a=6&t=6&d=30    
Relatively standard Armorer build, with focus on shotguns and double deployables.   
Loadout to use:  
Use a primary shotgun of your choice, but 160 damage class is recommended due to the "Berserker" and "Overkill" combo, allowing you to gain a massive damage increase. Secondary can be a shotgun to gain benefits from overkill, a SMG to deal with Bulldozers, a high accuracy weapon for long range, or any weapon with shield AP capabilities. Any 35+ damage class melee to help with Bulldozers. Molotovs could be a good source of self damage if you want to activate berserk, but you can swap them for anything else. 

-----

# Rogue (2/5):

| Vanilla (9th card) | Gilza (9th card) |
| -------- | -------- |
|  ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Rogue_vanilla.png)  | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Rogue.png)  |

### Changes Summary
Added movement buffs and crouch dodge to define this deck as a pure mobility dodge deck. Weapon swap speed bonus was lowered to compensate Gilza's default increased weapon swap speed - total increase is actually faster than vanilla rogue.

### Build(s) to try
Recommended skills: "Bullseye", "The Professional" and/or "Surefire" to stack body armor piercing chance, First Aid Kits, "Revitalized" basic because dodge gain from aced version is not required, however you could use it for shorter cooldown on higher difficulties.

#### Run and Bodyshot
https://pd2builder.netlify.app/?s=xk001000d010-5Ej00yl1S00g100&p=3&a=0&t=4&d=5  
Ultimate speed build. 90% of the time you will be sprinting or crouching to gain extra dodge, hip firing your weapons and armor gating with "Bullseye". Use silenced weapons to gain 90% total body armor AP chance. Basic "Inspire" and "Swan Song" combo allows you to practically never fail a revive, so you don't even have to use stunning throwables.  

Loadout to use:  
Use silenced AR's with 100 or 200 damage to hit breakpoints for crits. Any other damage class weapons under 200 would also work great, but if you want to be a DS difficulty min-maxer just go for those 2. You can use a secondary with shield AP, but due to your high mobility, you should not have any trouble flanking shields, potentially saving on ammo by not using an ammo hungry AP weapon. Silenced secondary SMG's are recomended for their DPS at point blank range and their synergy with equipped skills, so even if you want an AP weapon, use one of the SMG's that have AP ammo. Electric melee for utility, or weapon butt if you need extra concealment. Keep total detection <25.

-----

# Hitman (5/5):

|  | Updated cards - 1, 3, 5, 7 |
| -------- | -------- |
|  Vanilla | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Hitman_vanilla.png)  |
|  Gilza | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Hitman.png)  |

### Changes Summary
This rework is very far from the original deck because vanilla version is just so bad and boring. If you want to play a good and fun armor recovery focused deck - play Yakuza.  
- Card 1: Now rewards you for landing "badass" kills with throwing knives and/or melee weapons, to somewhat fulfill the fantasy of John Wick movies. Added extra armor to allow armor breakpoints on DS difficulty.  
- Card 3: Kept akimbos buffs the same (-16 in vanilla is an error, actual buff is just -8). Converted armor recovery bonus into a temporary bonus (similar to "Overkill" skill), and to keep original deck's idea of providing weapon specific bonuses, this buff had it's trigger limited to specific weapon types.  
- Card 5: Now provides 8 (12 on DS) seconds of invulnerability with a 30 second cooldown (effective cooldown is 30-8=22 seconds), if you manage to secure a very specific combo. This combo is extremely difficult to achieve, especially at higher difficulties, which makes the reward that you get somewhat balanced.  
- Card 7: Having a bounty system on a perk deck that is named "Hitman" is just simply too cool not to do. After killing your bounty you will now improve aspects of previous hitman-specific perk cards, making the user more effective for a short while.

### Additional tips
Use firearms to constantly activate recovery for the passive bonus, use melee/throwables in a pinch for a little bit of armor gating, and if you see a group of enemies clumped up together try to activate the kill combo off of them and go berserk. Or you can simply play it as you would in vanilla, if you manage to maintain your bounty bonus active as often as possible, allowing the recovery bonus to be as high as in vanilla.

### Build(s) to try
Recommended skills: "Bullseye", akimbo/SMG/pistol skills for armor recovery bonuses, melee skills for the combo. ICTV armor is favored.

#### Default
https://pd2builder.netlify.app/?s=xa0-64V0-9010128T0138&p=4&a=6&t=b&d=3  
This is a complete rework, so maybe there are some other better builds for it that i am yet to figure out, but this is probably the safest option for utilizing perk's new benefits.
  
Loadout to use:  
Use silenced pistols in both slots for body armor AP chance benefit. To gain most benefit from the "Berserker" firearm damage boost you can use weapons with 250, 125 and 63 damage. Use throwable knives/axes/cards to activate combo and armor heal. Use a 100 damage melee, because with basic berserk it will be a reliable oneshot, allowing for relatively easy combos, as those weapons have a almost perfect cooldown timing between swings for the combo, as long as you don't miss melee hits. 

-----

# Crook (2/5):

| Vanilla (9th card) | Gilza (9th card) |
| -------- | -------- |
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Crook_vanilla.png)  |  ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Crook.png)   |

### Changes Summary
Added 75% body armor AP chance. This deck was also significantly improved via indirect buffs to the Ghost's Artful Dodger sub-tree, and damage resistance changes.    
Somewhat unimportant: armor buff values were lowered at starting cards a bit to make changes to other decks - this only affects crook if you don't have it maxed out at full cards, because max bonuses are still exactly the same.

### Build(s) to try
Recommended skills: "Bullseye", "Surefire" or "The Professional" for body armor piercing chance, "Revitalized" and any armor related skills.

#### Bodyshot maniac (DW difficulty and bellow)
https://pd2builder.netlify.app/?s=xa0-6xc0-6xs000P5g00g100&p=5&a=1&t=k&d=3  
Run and gun sort of build, with 100% AP chance against body armor. And AOE stuns from "Shockwave". This build is focused a bit more on survivability, if you decide to, you can alter it a bit and get more weapon specific skills by reducing "Sneaky Bastard" and "Low Blow" to basic versions and limiting your concealment limit further.    

Loadout to use:  
Any assault rifle of your choice (lower damage classes preferred), focusing on concealment and accuracy. Secondary flamethrower for shields and decent DPS. Use and throwables like axes/knives/cards to save on ammo, or javelins against bulldozers. Keep total detection <25.

#### Default (DS difficulty specific)
https://pd2builder.netlify.app/?s=xa004100xc0-90wj1k00g11I&p=5&a=3&t=b&d=3  
2 tap armor and 35 dodge, same as vanilla. Unlike vanilla, this one is cheaper to build, and has additional passive armor gating from basic "Revitalized". Keep total detection <25.  

Loadout to use:  
Any assault rifle of your choice (lower damage classes preferred) with a silencer, focusing on concealment and accuracy. Secondary flamethrower for shields and decent DPS, or any other low damage class weapon with shield AP. Use 35+ damage class melee with high concealment against bulldozers, and throwable axes/knives/cards to save on ammo.

-----

# Burglar (3/5):

|  | Updated cards - 3, 5, 7 |
| -------- | -------- |
|  Vanilla | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Burglar_vanilla.png)  |
|  Gilza | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Burglar.png)  |

### Changes Summary
All passive stealth bonuses were buffed from 10-20% to 25%. Added dodge and armor bonuses to LB vest specifically to better enable the "Hybrid" stealth-loud playstyle. Added silencer concealment buff to allow for greater weapon variety.

### Additional tips
General playstyle in loud should be sniping, because enemies will target you less if you stand still, and because enemies also always target you less if you are further away from them than your teammates are. Enemies also always focus you for a few seconds after you damage them, so it's recommended you run one-shoting weapons, such as snipers and DMRs.

### Build(s) to try
Recommended skills: "Bullseye", "Inner Pockets" for LBV concealment, "Die Hard" for LBV armor, "Optical Illusions" to stack silencer concealment, any dodge skills, stealth skills if you are doing hybrid.  

####  Backline Sniper (not a stealth/loud hybrid)
https://pd2builder.netlify.app/?s=xk000V00940-90xixs00g100&p=6&a=1&t=a&d=5  
Stay behind your team and snipe enemies before they get a chance to even shoot at you. Don't forget to stay crouched to gain burglar's benefits.    

Loadout to use:  
650 damage class sniper rifle and a 250+ damage class secondary SMG in single fire mode, to gain benefits from ammo efficiency, with ability to go full auto against bulldozers. Both weapons should be silenced and your total detection should be <25. Use any high concealment melee of your choice. Throwable axes and such are recommended to not get caught off guard during a reload.

-----

# Infiltrator (1/5):

|  | Updated cards - 1, 3, 5, 7 |
| -------- | -------- |
|  Vanilla | ![](https://github.com/irbizzelus/random-noncode-stuff/blob/main/Gilza_pics/Perk_Images/Infiltrator_vanilla.png)  |
|  Gilza | ![](https://github.com/irbizzelus/random-noncode-stuff/blob/main/Gilza_pics/Perk_Images/Infiltrator.png)  |

### Changes Summary
This perk deck is indirectly buffed by damage resistance changes and the "Underdog" skill activation, so the DR bonuses were reduced. Overall survivability of this perk is MUCH better than in vanilla, since your max potential damage resistance is easier to activate and upkeep. Melee bonus was tweaked for new melee damage stats.

### Build(s) to try
Recommended skills: "Bullseye", ICTV armor, "Underdog" for DR stacking, melee skills. "Frenzy" if you want to fully stack damage resist, which is favored heavily on this deck, even if it comes at a health cost.

#### DMG resist overload
https://pd2builder.netlify.app/?s=010912018N1Q120-610-71I&p=7&a=6&t=j&d=0  
Use bipodable LMG's to gain damage resist while bipoded, and stack a huge amount of damage resistance. You can swap "Shock and Awe" aced for "Bullseye" aced if you want to upkeep your position for longer (not recommended for DS difficulty). You can also swap "Gun Oil" in Technician for "Nine Lives" aced for an extra down and 3 spare skill points. "Partners in Crime" allows you to gain 2 tap health for DS difficulty, so if you play at lower difficulties you can replace convert skills with anything else.   

Loadout to use:  
Bipodable LMG of your choice, and a secondary SMG for close quarters combat, since LMG's deal reduced damage at point blank. Bipodable LMG's tend to have good enough accuracy to deal with snipers, so the only other option you can go for is a secondary to deal with shields, if you decided to go for aced "Bullseye" instead of aced shock and awe. Use Viper grenades to make teammate revives easier, but avoid throwing them too often. Use any melee of your choice, but 35+ damage classes are recommended.

#### Pistol'ing
https://pd2builder.netlify.app/?s=xa003001nE0-9010-4Rg10f&p=7&a=6&t=b&d=3  
A more health focused build instead of usual damage resist. And grenade launchers.   

Loadout to use:  
Primary grenade launcher, preferably the Piglet to get the most out of the "Swift Hands" offhand reload skill. High velocity rounds are recomended since primary slot GL's have a good ammo pick up rate, and your secondary pistols should be really hard to run out of ammo with if you have zerk working often enough. Speaking off, secondary: any pistol of your choice except for 450 revolvers as those don't benefit from pistol damage boosting skills nearly as much as other pistols. 68+ damage melee against both normal enemies and bulldozers if you stack "Bloodthirst".

-----

# Sociopath (1/5):

| Vanilla (1st card) | Gilza (1st card) |
| -------- | -------- |
|  ![](https://github.com/irbizzelus/random-noncode-stuff/blob/main/Gilza_pics/Perk_Images/Sociopath_vanilla.png)  | ![](https://github.com/irbizzelus/random-noncode-stuff/blob/main/Gilza_pics/Perk_Images/Sociopath.png) |

### Changes Summary
This perk deck is indirectly buffed by damage resistance changes and the "Underdog" skill activation. The only direct changes to the deck are to the melee damage bonus and it's timings to make it feel better.

### Additional tips
Tip for both vanilla and Gilza - this is not a melee deck, despite how many buffs it gives to melee. This deck provides powerful armor regen/gating at mid ranges, especially if you are using one-shoting weapons, so focus on that.

### Build(s) to try
Recommended skills: "Bullseye", ICTV armor, "Underdog" for DR stacking, melee skills, "Frenzy" if you want to rely more on damage resist and less on health.  

#### Shotgunzzz
https://pd2builder.netlify.app/?s=010010wt4Xxk0-81010-41a5&p=8&a=6&t=9&d=0    
Using high damaging shotguns allows to gain kills reliably every 1 second or so, maintaining high armor level and keeping up with the deck's cooldown. Use melee to refill your health whenever you need to, and don't be afraid to get up close and personal with enemies. You can also remove some melee skills, since you don't need them all on lower difficulties against bulldozers, to ace "Fully Loaded" and get even greater ammo economy, especially if you decide use custom ammunition on shotguns.
   
Loadout to use:  
900, 450 or 325 damage class primary shotgun, modded for accuracy, with default ammunition. Use any high DPS secondary shotgun with default ammo to deal with bulldozers, if your bloodthirst stacks are low, or use it with buckshot for AOE damage. Try to rely on melee or your throwable javelin when dealing with bulldozers. Use any melee of your choice, but 50+ damage classes are recommended.

-----

# Gambler (5/5):

|  | Updated cards - 1, 3, 5, 7, 9 |
| -------- | -------- |
|  Vanilla | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Gambler_vanilla.png)  |
|  Gilza | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Gambler.png)  |

### Changes Summary
Even though this is a full rework, the general idea of "pick up ammo for bonuses" is still here, but with a more "gambly" twist!  
Adjusted all perk cooldowns to be at 4 seconds for consistency. Added more elements of random chance by allowing self-damage from pickups. Improved supportive capabilities with shorter cooldowns and more consistent healing amounts. Improved survivability by adding dodge to the final card, but also kept it's amount random to match the "gambling" nature of the perk deck.

### Additional tips
Dodge amount you gain stays with you forever, so you might want to avoid picking up ammo boxes if your dodge chance and health are maxed - to avoid them from rolling negative effects.

### Build(s) to try
Recommended skills: "Bullseye", "Sneaky Bastard" and "Revitalized" for dodge, "Hostage Taker" for additional regen, "Partners in Crime" for more health, "Up You Go" for more health after being revived.

#### Ultimate ammo guy
https://pd2builder.netlify.app/?s=016V1400c11Q0-82h5g00g100&p=9&a=0&t=j&d=0  
Embrace ammo supportive playstyle. Using ammo bags for yourself would, most likely, not be required since you already have enough ammo from "Fully Loaded" with crits, but your teammates will thank you. Keep your total detection <25.    

Loadout to use:  
125 damage class Assault rifle modded for accuracy and concealment, since "Designated Marksman" skill is already helping you with recoil. 100-155 damage class SMG modded for stability and concealment, mostly to melt bulldozers at point blank ranges. Use gas/concussion grenades to help with revives. Any high concealment melee of your choice.

#### Survival focused
https://pd2builder.netlify.app/?s=xa0H0-4d0010-82R1i00h200&p=9&a=0&t=4&d=3  
An overall safer build. Yes, having "Up You Go" aced is more important than a 4th down on this deck, as getting back to full health could be a real struggle with this deck's RNG, and you might instantly get downed again after being revived, wasting a down for nothing, just because you decided not to use UYG.    

Loadout to use:  
125 damage class silenced Assault rifle modded for stability, generally for CQB. A secondary 200+ damage SMG modded for accuracy for the rare scenarios when you need to deal with a sniper. Use concussion/zapper grenades depending on heist duration. Any high concealment melee of your choice. Keep your total detection <25

# Grinder (1/5):

| Vanilla (9th card) | Gilza (9th card) |
| -------- | -------- |
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Grinder_vanilla.png)  | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Grinder.png)  |

### Changes Summary
Increased AP chance by 5% (big wow) to allow for this stat to work better with other AP skills.  
QOL update not mentioned in the cards above: Grinder can now gain regeneration stacks from weapons that stun enemies and also by shooting converted enemies. This was done to make heal-on-damage effect more consistent with other perks that have the same heal-on-damage bonuses. (aka Anarchist/Maniac)

### Additional tips
For DS specifically - use this deck if you have Crew Chief on your team for the 3 tap health breakpoint with fastest self-healing of all decks in the game.

### Build(s) to try
Recommended skills: "Bullseye", "Surefire" and/or "The Professional" for body armor piercing chance, "Partners in Crime" for more health. You could also use "Revitalized" if you want to rely on it's safety net dodge, but a LBV with "Die Hard" aced would probably be more reliable.  

#### AP Crits
https://pd2builder.netlify.app/?s=wb0914009k00120-6121S000300&p=a&a=1&t=1&d=3  
If silenced weapons are used you will have 85% chance to pierce enemy body armor total, allowing for some lazy aim. Keep your regen stacks up as much as you can, to maintain regen immediately after armor break. If you feel confident enough, you can replace "Up You Go" and "Designated Marksman" with melee skills to help with bulldozers, though SMG with crits should be more than enough to deal with them.  

Loadout to use:  
<=155 damage class assault rifle modded for accuracy and concealment, recoil may be partially ignored since you get a decent boost to it from designated marksman skill, but don't completely ignore it, since gun oil will increase your rate of fire, affecting your recoil. Weapons with high rate of fire recommended. Use any <=200 damage class SMG as secondary for close quarters combat and to deal with bulldozers. Any high concealment melee of your choice. Keep total detection <25.  

#### Breacher
https://pd2builder.netlify.app/?s=010-694iF381W0-410-6j14&p=a&a=1&t=j&d=80  
Ultimate objective build, with a lower focus on survivability and DPS.  

Loadout to use:  
Any primary weapon of your choice. Saw as secondary on heists where saw can be useful, use it in combat as well, since it gets ammo pick up from used skills. If you don't think that saw will help on the upcoming heist, swap to any secondary which can help you deal with shields, or any weapon with Damage Over Time effect, to help you upkeep your grinder heals. Use any melee you prefer to deal with bulldozers. DOT throwables prefered.

# Yakuza(4/5):

|  | Updated cards - 1, 7, 9 |
| -------- | -------- |
|  Vanilla | ![](https://github.com/irbizzelus/random-noncode-stuff/blob/main/Gilza_pics/Perk_Images/Yakuza_vanilla.png)  |
|  Gilza | ![](https://github.com/irbizzelus/random-noncode-stuff/blob/main/Gilza_pics/Perk_Images/Yakuza.png)  |

### Changes Summary
Improved anti-healing part of the perk deck by nullifying any healing from any source, except for deployables. Heal on revive is now always set to 10%, even on lower difficulties, to improve reliability of the deck. Added 3 new effects:
1) Resistance to armor piercing shots (from snipers) - was added to make this deck less risky, since you have to run at low health to gain benefits.
2) Resistance when getting shot from behind (180° behind you) - was added to make the "duck to cover" gameplay less frustrating. You are already required to almost instantly react to your armor being broken and seeking (or ducking in) cover on higher difficulties, getting flanked makes your gameplay even less powerful than it already is. This feature mostly will help you run from cover to cover, or protect you from flanking enemies, without allowing you to fight back with such high damage resistance.
3) Resistance to armor suppression effect - for those who know what this does: suppression doesn't happen at all anymore, but total recovery will still be increased by 0.5 seconds when shot.  

For those who don't know what armor suppression effect normally does:  
Armor suppression is an effect that applies to you when you are getting shot at, regardless of if you are getting hit or not. If you get suppressed while your armor is recovering, the armor recovery timer is reset to it's maximum duration, and then 1 extra second is added on top from suppression. Practically speaking, this effect is always applied to you because main source of damage in this game is enemy bullets, but there are a few instances when you can receive damage without this effect like melee or fire damage. Additional armor recovery time which suppression adds will always be equal to 1 second, because it's not affected by armor recovery skills. This is why having 25% armor recovery bonus will improve your armor recovery to (3 * 0.75) + 1 = 3.15 seconds, instead of expected 4 * 0.75 = 3 seconds, when you get shot at. This means that even if your armor recovery bonus was something like 999999%, your armor recovery after being shot would still be 1.00001 seconds long.
New resistance effect that you gain from Yakuza will reduce this suppression effect timer to always be 0.5 seconds instead of 1 second, and will also remove armor recovery timer reset if you got shot at, but did not take any damage, making both swat turret vans and random nearby shots completely irrelevant for your armor recovery.

### Build(s) to try
Recommended skills: "Bullseye", ICTV armor, "Frenzy" aced to stack damage resistance and get lower health, armor and armor recovery skills.  

#### Duck and Snipe 'em
https://pd2builder.netlify.app/?s=09002V00cP10-91010-411I&p=b&a=6&t=6&d=3  
Pay close attention to your armor status and duck from and into cover depending on how you armor is doing. Since your armor regeneration time is extremely quick you can have extremely high out of cover uptime. Also don't be afraid of running away, since your damage resistance against enemies behind you is extremely high. Use molotovs to bring your health as close to 0 as possible to speed up your armor recovery, after you have interacted with a Doctor Bag. Use melee against bulldozers.   

Loadout to use:  
450 or 250 damage class assault rifle. You can use an AP kit on those rifles, allowing you to avoid getting shock and awe, and getting extra 6 skill points, that you probably should invest in melee or survivability skills. Use a 250+ damage secondary SMG in single fire to gain benefits from sharpshooter sub tree skills, you may also sometimes switch to full auto fire mode to deal with bulldozers, but melee should be preferred against them in most situations. Use molotovs to bring your health down, and use a 68+ damage class melee for bulldozers.

# Ex-president (4/5):

|  | Updated cards - 1, 3, 5, 7, 9 |
| -------- | -------- |
|  Vanilla | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Ex-president_vanilla.png)  |
|  Gilza | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Ex-president.png)  |

### Changes Summary
Made this perk easier to use. You don't have to run an explosive shotgun to break your armor for self-heal anymore, and teammates' kills now benefit your armor recovery, which was also made into a more conistent buff. All armors now have new stored health amounts. Synergy with dodge skills was removed.
- Card 1: Instead of losing all stored health upon armor recovery, player will now only lose however much stored health was used to recover their primary health, and then 48 more points. This was done to allow for player to maintain stored health easier, especially in cases where stored health wasn't even used to heal any health. This buff mostly targets low armors, since the dodge aspect of this deck was nerfed.
- Card 3: Terminology updates for description consistency. 
- Card 5: Replaced 15 passive dodge chance with new "Static" dodge chance, which can not be adjusted by any skills or armors (yes, ICTV has 20 dodge). This dodge chance allows for all armors to gain extra survivability equally, since you will always trade amount of stored health, which is more important now, for armor. This does bring the 2 Piece suit down, since you can't get 30 passive 40 running dodge anymore, but this is a small price to pay, in my opinion, considering that this version makes literally every other armor usable, depending on your build.  
- Card 7: Added "shield"/"absorption" mechanic for stored health to improve survivability by making stored health take damage first, before your actual health. This allows for low health situations to be less frustrating, since now after your armor is destroyed, even if you were to take damage to your health, stored health will be depleted first instead. Also while at full health you can also get better benefits from stored health after your armor breaks.  
- Card 9: Vanilla version increases your armor recovery timer's depletion rate by a certain % after a kill. So if your timer is at 4 seconds, depending on your armor, this recovery timer may end up being 0.28-1 seconds long after a kill. Despite how good this is, there is 1 issue however: this only applies if your armor is completely broken. New version of this skill is much more reliable since it now always applies the bonus to armor recovery, resetting only when your stored health was consumed to either shield or restore your primary health. This bonus is also increase'able by your teammates' kills, not just yours, to expand on the team-reliance aspect that this deck provides in vanilla.

### Build(s) to try
Recommended skills: "Bullseye" is the only mandatory skill, as this deck has one of the highest variety options. Keep in mind that you can't play aggressively with this perk unless your stored health is high/maxed out. High dps builds can help you gain this stored health, while high survivability builds can rely on teammates' kills for survival, while providing them with support options like breaching charges, drill skills, ammo etc.

#### Tactician 
https://pd2builder.netlify.app/?s=xkgF0500s1g13830xk0010-5g100&p=c&a=2&t=h&d=50  
A mostly support oriented build with some weapon improvements and overall a more passive playstyle, oriented at flanking and suppressing enemies. Extra deployables, drill skills and "Swan Song" + basic "Inspire" combo for revives.   

Loadout to use:  
Use any LMG that does not come with a bipod by default, preferably modded for stability, but try to keep accuracy decently high as well. Secondary is any SMG with high accuracy and AP ammo. Despite not having body armor piercing, you may still benefit from basic "Body Expertise" by either shooting arms and legs, or by flanking enemies, but you should try to position yourself in a way where enemies are mostly looking away from you, panic from basic "Stockholm Syndrome" should help with that too. Tazer melee for utility. Armor can be swapped at will depending on the heist, but BV is a good middle ground.


# Maniac (4/5):

|  | Updated cards - 1, 5, 9 |
| -------- | -------- |
|  Vanilla | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Maniac_vanilla.png)  |
|  Gilza | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Maniac.png)  |

### Changes Summary
Replaced vanilla's dual timer set up (one from "stacks on damage gain" and another from "stacks depletion") for a new, more "Maniacal" style requirement to keep the damage up. Instead of depleting stacks passively, you will now start to deplete your stacks if you haven't dealt damage in the last few seconds. This makes upkeep of the max bonus easier, since you just need to shoot something once every few seconds. Because amount of dealt damage to keep the stacks from depleting is irrelevant, DOT (damage over time) effects are favored heavily. Overall stack depletion rate (amount of stacks lost per minute compared to vanilla) was increased to compensate ease of use.  
Additionally, while playing on DS difficulty you can now get up to 72 max damage absorption on yourself, to allow for a much easier 3 tap armor setup.

### Build(s) to try
Recommended skills: "Bullseye", ICTV armor, "Slow and Steady" for a cheap source of DR as long as you use LMGs, "Frenzy" for DS difficulty to get 3 tap armor at max Hysteria stacks.

#### Vomit inducing
https://pd2builder.netlify.app/?s=wb0-4wjfM0-90101200g13I&p=d&a=6&t=1&d=3   
Shotgun build with focus on poison Tombstone slugs.   

Loadout to use:  
Both primary and secondary weapons are a 160 damage shotgun with tombstone slugs and a silencer, modded for 68+ accuracy to reach 100 accuracy while ADS'ing. Secondary can be swapped for a higher damaging shotgun with same rounds if you want some extra range against bulldozers and such.
 Tombstone slugs combined with silencer AP chance skill guarantee body armor piercing, and that's very useful as this slug comes with multi-enemy penetration by default as well, allowing for collaterals. Guaranteed stagger of the round and it's poison DOT effect allow you to take less damage from enemies and maintain Hysteria stacks for slighlty longer. Tombstones also get better range, allowing you to deal with snipers as well. "Shock and Awe" is used against shields. Melee skills and a 68+ damage melee against dozers. Any throwable that can allow for a quick stun and DOT is great, except for poison greanades, as their pickup is very low.

# Anarchist (2/5):

|  | Updated cards - 1, 9 |
| -------- | -------- |
|  Vanilla | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Anarchist_vanilla.png)  |
|  Gilza | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Anarchist.png)  |

### Changes Summary
There are 2 important changes:  
1) Armor gating is now achieved easier if you run high end armors instead of low end armors, since bigger armors have shortest time in-between regeneration
2) Chosen armor affects amount and cooldown of the "armor regen on enemy hit" effect from the 9th perk card, and similarly to the first effect it has shorter cooldowns for higher armors
QOL update not mentioned in the description: sentry guns can now activate the "on damage" armor regeneration part of the perk, to make it more consistent with other heal-on-damage perks (aka Grinder/Maniac).   

Basically all armors are now flipped. This overall is a side grade to vanilla version of anarchist, since you can get more armor gating from ICTV than what vanilla anarchist suit allows, but at the same time you can not build crits+zerk set ups anymore with best gating, while also being slowed down by heavier armor.      
Since changes above are mostly focused at DS difficulty where armor gating is important, another small change was made for lower end armors, which favors lower difficulties. Your total amount of armor gain per minute is higher with lower end armors, like the suit. This is true for both passive and on-damage effect. So if you've preferred to run ICTV anarchist in vanilla on lower difficulties, you can now go for something like a HBV or the suit, to gain movement speed and about the same armor gain per minute.

### Build(s) to try
Recommended skills: "Bullseye", and even that one is a maybe, since you don't HAVE to have it to gain armor gating, but it is useful to refil armor if aced version is used.   

#### Heavy weapons guy
https://pd2builder.netlify.app/?s=100012006F1Q0-41Y1010-71c&p=e&a=6&t=6&d=0  
While bipoded and hitting headshots you can maintain your armor up for a long time, since your damage-taken to armor-recovered is so heavily tilted in your favour. Don't forget to use "Insider Assets" - thats the only support skill in this build.  

Loadout to use:  
Any bipod'able LMG as primary, and a secondary grenade launcher, preferably with area denial grenades like fire or gas, but default can also work. Rocket launcher secondaries or SMGs with AP ammo also work. Use any throwable you want, molotovs are best option to activate berserker on yourself, or to bring your health down to the 50% threshold. If you use molotovs, using gas nades in your secondary launcher is a great idea to help with teammate revives. Use any melee of your choice, but 68+ damage classes are recommended.

# Biker (4/5):

|  | Updated cards - 1, 3, 5, 7, 9 |
| -------- | -------- |
|  Vanilla | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Biker_vanilla.png)  |
|  Gilza | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Biker.png)  |

### Changes Summary
Functionality of the deck's core is unchanged - "Stack of Regeneration" is a term that was invented for the healing effect you get to try to make new description make more sense while describing how the perk actually works on the back-end, to give players who wish to optimize their playstyle more information.    
- Added a little bit of armor and health to improve passive survivability and allow for armor breakpoints on DS.  
- While at full armor and health "Stacks of Regeneration" will not be added anymore to avoid potential waste of cooldowns.    
- "Overstack Prevention" cooldown was added to avoid potential waste of cooldowns. While this extremely short cooldown is active, any incoming "Stacks of Regeneration" are ignored if your armor is higher than 0. This cooldown is completely ignored while you have no armor remaining, which allows for as much armor gating as possible. This was added to avoid situations where a teammate of yours (or maybe even you) uses a grenade/rocket launcher, or a sniper with "Graze", gaining a big multikill on the other side of the map, activating 4 healing cooldowns for you for the next ~4 seconds, practically fully disabling your perk deck until your cooldowns are done.  

Overall these changes were made to make this deck much more consistent, and it also no longer requires infoHUD's of any sort to track your stacks to survive - you almost always will have stack slots available to gain regeneration.

### Build(s) to try
Recommended skills: "Bullseye", ICTV armor. Health skills are actually discouraged as this deck has one of the greatest healing speeds in the game.  

#### Jack of All Trades
https://pd2builder.netlify.app/?s=wb4b50004H1k1a0-610-5g100&p=f&a=6&t=h&d=03  
The ultimate "i don't want to think" or "Generalist" build, which will work in any situation on almost any heist. Avoid maps with big open spaces like Heat Street and Bomb:Forest, but most other maps are fine. Your survivability is relying on your teammates' kills as well as your own, allowing you to armor gate from this perk even when there are no enemies within your view, and also having decent health regen. Using double deployables allows you to be prepared for any team setup and any heist, while "Fully Loaded" allows you to use any weapon you want. You can remove aced "Combat Medic" and "Gun Oil" to equip "Bloodthirst" to get a melee option against bulldozers, but as long as you are using 250 or 450 damage class weapons, bulldozers won't be a huge threat for you, allowing you to mostly use melee against standard units.   

Loadout to use:  
Any weapons you want if you remove "Gun Oil". Otherwise 450/250 assault rifle as a primary is most likely going to fit best due to their DPS and versatility. Akimbo weapons not recommended due to low total ammo amount, which leads to bad ammo bag efficiency. Any melee you want, i prefer 35 damage class. Pick your grenades depending on your team's setup, you may need help with crowd control, revives, area denial or just standard explosives for damage and anti-shield. Do not use throwable axes/knives/cards because fully loaded aced allows for effective ammo pick up for explosive throwables, which is your main anti-shield source.

# Kingpin (0/5):

### Changes Summary
Same as with armorer, this deck is here to let you know that it has no changes. Descriptions were updated for card #1 and #9 to fix incorrect values and let you know that kills refill 1 second for the cooldown.

### Build(s) to try
Recommended skills: "Bullseye" and "Hostage taker" for passive healing on difficulties lower than DS.  

#### Survivalist
https://pd2builder.netlify.app/?s=xk0p1000ch10-9101G000p14&p=g&a=3&t=g&d=5  
Fairly standard kingpin gameplay, with unseen strike being your main DPS skill. Since you can force enemies to damage you, while being semi-invulnerable you can activate the damage activation part of the skill, then go to cover for 6 seconds, activate crit boosts, and go on a kill spree to recover your injector. Repeat this cycle endlessly.  

Loadout to use:  
Primary focused on accuracy, secondary focused on DPS or shield AP. Kobus 90 with AP ammunition attachment is a solid option. Any 68+ damage class melee to deal with bulldozers, or, if one of your weapons has shield AP, a 35 damage class melee to compensate lower ammo pick ups with more melee kills.

# Sicario (4/5):

|  | Updated cards - 3, 9 |
| -------- | -------- |
|  Vanilla | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Sicario_vanilla.png)  |
|  Gilza | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Sicario.png)  |

### Changes Summary
Improved Sicario's neutral game by making the 3rd card "Twitch" much more reliable, as well as a few other QOL improvements.

Card 3: Basically made the card work as it's described in vanilla's description. In vanilla, despite what the description says, the skill works differently, and you should understand how it works in vanilla first:    
Any time you take bullet damage, you will receive the 20% dodge bonus to yourself, after which the 4 second cooldown activates, during said cooldown you are not allowed to gain more dodge from this card. After the cooldown is over, taking bullet damage again will add 20% more bonus dodge from this card, and the 4 second cooldown is activated again. If at any point you dodge, you lose any amount of accumulated dodge you got from this card.    
The obvious issue you may notice, besides inaccurate description, is the fact that this skill, even if you know how it works and have info huds tracking it's cooldowns and values, is still basically useless, because it will provide you with bonus dodge completely randomly, making it extremely unreliable.    
Gilza's rework will now work as it's actually described in vanilla: any time you take bullet or melee (that's new) damage you gain 15% dodge without any cooldowns. If you take 2 hits in a row, you have 30% bonus dodge from this card now. After you successfully dodge by any means, this dodge bonus is now removed, and the skill goes on cooldown during which you can not receive any bonus dodge from it.    
To make this, much more reliable and predictable skill balanced, dodge gain was reduced from 20% to 15%, and the cooldown itself now scales with used armors (because having a reliable dodge which fully refills armor on ICTV would be busted). Cooldown scales from 2.5 (suit) to 14 (ICTV) seconds. This makes sicario's neutral game without the smoke much more reliable and easier.   

Card 9: Made description more accurate, as this card never affected neutral cards, like medic bag interaction speed. Additionally, while you are standing inside of the smoke screen, the 3rd card's cooldown will be prevented from activating, allowing the dodge bonus to potentially climb to 100% chance, because it's never reset.    
This was done to make sicario smokes a much more reliable survival tool, because having to gamble for your life after using an ability with an effective 50 second long cooldown seems absurd when anarchist/armorer get 2 seconds reliably every 13 seconds. Also keep in mind, that even though this ability can allow you to reach "god mode" by getting you to 100% dodge via the 3rd card, it may only do so if that card is not on cooldown already. This is important mostly if u are going to give high end armors like ICTV a try, since lower armors' cooldowns are shorter and will most likely become available while you are in the smoke.

### Build(s) to try
Recommended skills: "Bullseye", "Hostage taker" and/or First Aid Kits for health regen, dodge skills. "Revitalized" is discoraged, as the armor regen on dodge is already basekit of Sicario. You could still use it for extra dodge as a safety net, but it would probably be too expensive, considering it's cooldown.

#### Supportive SSmokey SSSniper
https://pd2builder.netlify.app/?s=5O5g0V008110-7102h14000h00&p=h&a=0&t=e&d=5  
Use your smoke to help with revives, objectives, or if you feel like situation is threatening enough. "Inside man" is a great supportive skill, even if it's not viable on every heist. Aced "Swan Song" allows for both clutch moments and great damage bursts. "Stockholm Syndrome" will elevate your survivability if your team did not bring enough doctor bags, and will allow for some additional crowd control if your stacks are high enough.   

Loadout to use:  
Any sniper rifles you prefer, 1600 are perfect for graze due to their breakpoints, but 950 lever actions have one of the best total damage outputs if you only reload them from empty, while using "Body Economy" skill. Secondary should be a sniper as well, preferably the North Star, as it allows for best DPS bursts against bulldozers. Use either tazer or a poison melee weapon for utility, or run weapon butt for highest concealment bonus, which is helpful for building concealed snipers. Keep total detection <25.

# Stoic (1/5):

|  | Updated cards - 1, 7, 9 |
| -------- | -------- |
|  Vanilla | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Stoic_vanilla.png)  |
|  Gilza | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Stoic.png)  |

### Changes Summary
All the changes are numerical, for the most part reducing effectiveness of this perk deck, mainly by nerfing it's ability to consistently heal.
- Card 1: Changed direct to indirect damage split from 75% to 70% to increase incoming damage taken. Made damage-over-time part of the damage split drain health in 10 seconds instead of 11.2 (12 is vanilla's inaccuracy), dealing damage to player faster.
- Card 7: Cooldown gain while at low health reduced from 2 to 1.5 seconds, and changed the "low health" threshold to 45%. This skill should now activate much more often, improving survivability as compensation for the nerfs in the first perk card.
- Card 9: Similarly to card 7, this card has a compensation for the first card, healing for a bit more health.

Overall this deck should feel about the same, but it now requires a bit more effort and better cover usage since you now take more damage faster. Self healing skills are even more important now.

### Build(s) to try
Recommended skills: "Hostage Taker" and First Aid Kits for health regen, "Partners in Crime" for more health, "Up You Go" for more health after being revived.    

#### Meta Slave
https://pd2builder.netlify.app/?s=0R0H00xk1400380-6305g000100&p=i&a=3&t=c&d=53  
Gilza's revision of classic stoic izhma build, but you can run other guns than izhma now. You can replace "Die Hard" for "Up You Go" skill if you want to conserve your first aid kit usage after being revived, at the cost of slightly lowered total health. 

Loadout to use:  
160 primary shotgun and a 325 secondary shotgun. Use flechette on the secondary shotgun to deal with snipers. Secondary deployable can be switched out to anything current heist/lobby requires most. Use either tazer or a poison melee weapon for utility, or run weapon butt for highest concealment bonus. Keep total detection <25.

# Tag Team (2/5):

|  | Updated cards - 1, 5 |
| -------- | -------- |
|  Vanilla | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Tag_Team_vanilla.png)  |
|  Gilza | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Tag_Team.png)  |

### Changes Summary
Removed LOS (line of sight) requirement to the target. Increased timer extension per kill to maintain the effect for longer easier. Increased max possible damage absorption and reduced required amount of kills to get it, to improve survivability.  
This deck's main issue is how expensive it is to run (skill points wise), even though it does work pretty well when it's set up, so not that many changes were required.

### Build(s) to try
Recommended skills: "Bullseye", ICTV armor to gain benefits from damage absorption, "Hostage Taker" and/or First Aid Kits for health regen, "Partners in Crime" for more health, "Up You Go" for more health after being revived.

#### Shotgun Survivalist
https://pd2builder.netlify.app/?s=1G1W00xk6F10-910-6100&p=j&a=6&t=f&d=3  
Fairly simple build, take converts to gain health improvements, and then tag your teammates (preferably human players) to improve your survivability with absorption and constant health regen.  

Loadout to use:  
Use any shotgun you want as primary, preferably with AP slugs, and if you feel like being supportive you can use breaching rounds with pump action (450 damage class) primary shotguns, which allow for shield AP as well. Secondary shotguns focused on DPS are preferred. Use any melee of your choice.

# Hacker (1/5):

|  | Updated cards - 1, 5, 7 |
| -------- | -------- |
|  Vanilla | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Hacker_vanilla.png)  |
|  Gilza | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Hacker.png)  |

### Changes Summary
This perk deck is simply too good, and the main reason for that is just the ECM stun effect. Making ECMs activate less often allows for stun spam'ibility of this deck to go down, while other buffs, both to the deck and artful dodger skill tree, keep player survivability at roughly the same level if used correctly.
- Nerfed ECM cooldown to 150 seconds, nerfing it for both stealth and loud.  
- Cooldown gain per kill reduced from 6 to 4 seconds.
- ECM duration in loud increased to 9 seconds, to compensate longer breaks between ECM activations.
- Healing gained per kill was increased, to compensate longer breaks between ECM activations.
- Temporary dodge now requires 3 kills, provides 5% less dodge, but lasts longer, to compensate longer breaks between ECM activations.  

### Build(s) to try
Recommended skills: "Bullseye" and dodge skills. Health skilles are ok, but not required.

#### Default
https://pd2builder.netlify.app/?s=1G091400d010-9qBhI000100&p=k&a=0&t=d&d=3  
Keep total detection <5. Use PECM whenever you are either low on health, your temporary dodge is no longer active, or when you feel like you are in danger, but don't activate it as frequently as you would in vanilla, since cooldown is longer.  

Loadout to use:  
Any weapons that benefit from crits (a.k.a. guns with low damage with high rate of fire) and can get you to bellow 5 total detection work great. You can also use bows or crossbows, since they all have useful new breakpoints with crits. If you plan on using bows/crossbows, don't forget to bring additional weapon to deal with snipers. You can also utilize grenade launchers with default or HV explosives, for ease of activation of temporary dodge and healing during the PECM effect. You will most likely struggle getting <5 detection with grenade launchers, but 1-2% sacrifice of dodge may be worth the multi-kill potential of GL's. Use any high concealment melee of your choice.


# Leech (5/5):

|  | Updated cards - 1, 3, 5, 7, 9 |
| -------- | -------- |
|  Vanilla | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Leech_vanilla.png)  |
|  Gilza | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Leech.png)  |

### Changes Summary
Moved to Support category.  
Probably the most noticeable core gameplay difference relative to it's vanilla variant. Vanilla leech simply has too many things going for it. Is it supposed to be a kingpin replacement with activateable semi god mode? Is it supposed to be a support healing deck like gambler? Is it supposed to be a clutch deck that allows you to pick yourself up and carry your team to victory? This deck simply has too many aspects to make it make sense, while also being both overpowered and braindead easy to use if you combine it with mult-kill weapons like rocket launchers or "Graze" sniper rifles.  
This rework is my attempt to make this perk deck fulfill more of a supportive role, while keeping most features of this deck, even if some of them were changed significantly.    

Card 1:
- Increased cooldown from 40 to 60 seconds.
- Reduced amount of health segments from 5 to 4.
- Reduced threshold for damage that is required to deplete 2 segments in one shot from 200 to 150.
- Whenever you go down the Ampule cooldown is forced to at least 20 seconds, to prevent you from immediately reviving yourself if the deck is maxed out at 9/9 cards, and to also punish you for not using the cooldown. This makes new buffed "Messiah" a really good combo with Leech, allowing you to shorten your cooldown while downed easier.
- Removed teammate heal on damage taken.
- Removed invulnerability and self-heal after getting 2 kills.
- Replaced the previous 2 removed mechanics with a new one which combines them in a new way: After taking damage and losing 1-2 health segments you now get invulnerability for a short period. Securing a kill during the invulnerability period can recover 1 health segment and recover health for your teammates.
- Added new supportive feature: if you revive a teammate while the Amuple effect is active, after the Ampule effect ends you will get automatically healed, to improve your survivability.
- Added info about the 25% teammate healing reduction you get when you have additional Leech players on your team. This is a vanilla feature.

Card 3:
- Made the last stand mechanic more similar to the Swan Song effect, which does not allow you to heal or use FAK Uppers skill, because this threshold is harder to get to now, so you need to be punished more if you ever get to it. If you revive a teammate, you won't go down after Ampule effect ends even if you were at 0 health, to improve the new supportive nature of this deck.

Card 5:
- Updated description to signify teammate healing effect change, which is now triggered during the invulnerability state.
- Added healing for both self and a revived player after revives, to better establish this as a support deck.

Card 7:
- Moved total health bonus here, total health with Leech is still 414 health.
- Reviving teammates reduces Ampule cooldown by 10 seconds. Being revived does the same, to make effective cooldown punishment from going down only 10 seconds long.
- Reviving a teammate during the Ampule effect provides additional 10 seconds of cooldown recovery, after the Ampule effect is finished. This was added to make activation of the Ampule for the sake of reviving another player extremely valuable.

Card 9:
- Maximum possible amount of segments was changed to 5.
- Amount of healing while getting kills in the invulnerable state is now doubled at 2 segments. This allows you to reliably heal yourself while effect is active on lower difficulties, since you will mostly be taking 1 segment worth of damage, while allowing you to have a semi god mode on DS difficulty, since you mostly will be both losing and gaining back 2 segments. This is still a semi god mode, because you only have a short time period to get a kill and recover your health.
- Heal amount on teammates is increased even more.
- Self revive now has an additional cost of 40 seconds of cooldown to reduce frequency of un-losable gameplay scenarios.

### Additional tips
Please, please, please use "Painkillers" skill on higher difficulties. Bonuses that you get from teammate revives are not incredibly strong, while letting your teammates go down again because they are in a vulnerable position and you don't have this skill is selfish, foolish and generally not very nice. This is a general tip for using Inspire skill, but it applies to this new version of Leech the most.

Additionally, in case you didn't figure this out from description above, the main gameplay loop while the ampule is active, beyond trying to revive everyone, is to time your kills and damage taken. Upon taking damage under ampule's effect you get a 1 second window during which you need to get a kill which will trigger a heal for you and your team. This heavily favours burst damage weapons like shotguns and snipers, but can work with everything.

### Build(s) to try
Recommended skills: "Painkillers" for teammates, "Combat Medic" to get more sustain from revives while ampule is on cooldown, "Inspire" for easier revives, "Hostage Taker" and/or First Aid Kits for health regen, "Partners in Crime" for more health, "Up You Go" for more health after being revived. Specifically basic "Messiah" is favored heavily since it's extremely effective at shortening cooldown while downed, helping you use the ampule to self revive.

#### Default - shotgun focused
https://pd2builder.netlify.app/?s=1G0H00xkc10-9010-6H00&p=l&a=3&t=i&d=3  
As always, focus on reviving your team to get your cooldown up. Heals from activation of the ampule and passive regen from hostage taker should be enough sustain. Use Messiah's basic feature of being able to never fully go down to get your cooldown back, or activate it if you need to clutch the situation you are currently in.   

Loadout to use:  
450 or 325 damage class primary shotgun, either focused on dealing with multiple enemies by using Donald's Horizontal Leveller and 000 Buckshot ammo, or running default ammo for better ammo economy. Using 450 damage class primary with breacing rounds can also be considered on some heists. 325 damage class secondary shotgun with default ammo, focusing on mostly accuracy and DPS, to deal with snipers and bulldozers. Use slugs in the secondary if shields are a big problem for you. Use any melee you prefer. 

# CUSTOM PERK - Brawler:

| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Brawler.png)  |
| -------- |

### Summary
A perk deck focused on melee weapons and team "protection". You are supposed to be your team's meat shield, taking all the damage that you can, while being extremely limited with your weapon choices/usage, and being most efficient with melee weapons both in terms of damage and survivability bonuses.

Focus on melee and survivability skills the most. Do not assume that you have god mode, even if you currently have maxed bonuses. Use a sniper or a similar weapons to deal with snipers/shields, while running saw and melee as your primary weapons. Using ammo bags is not adviced, since your ammo capacity is reduced to 20%, and so is your ammo bag refil rate. Meaning that you will never be able to get a meaningful duration out of bulletstorm.

### Build(s) to try
Recommended skills: ICTV armor, "Bullseye" is not recommended at all, since passive armor gating you get from melee kills should be enough, but you might have to get it just to unlock ICTV. "Frenzy" aced is favored heavily due to low health bonuses of the deck. Melee skills are heavily favored. "Counterstrike" is effective to deal with bulldozers, allowing you to stun them just with the basic version. "Backfire" aced is extremely helpful since tazers can screw you over badly. Saw with "Saw Massacare" is favored as well, since this skill allows to pickup ammo for the saw always at the same rate, ignoring Brawler's debuff.  

#### Default
https://pd2builder.netlify.app/?s=09090001sz380-8580-421aN&a=6&t=b&d=3  
Relatively close to perfect build with this deck. Tank agro from your enemies, deal great melee damage with headshots, use a converted enemy as an additional anchor for your defensive bonuses, use "Counterstrike" against cloakers and to stun bulldozers, or even use it as a bonus damage option, if you run melees with less then 50 damage. Don't forget to go over Gilza's melee mod options to make melee-only playstyle more comfortable by using a melee-only mode keybind and/or disabling camera tilt for melee charging.  

Loadout to use:  
Any 100 accuracy primary that can deal with shields and snipers. So a sniper rifle most likely. Thanatos is probably the best option, to help you shutdown bulldozers, after their face shield plate is gone. Secondary saw is your main weapon, since it has identical stats to primary saw. If range is not a problem (on heists like No mercy) you can try double saw setup. Use throwable knifes/axes/cards for close-mid range kills, mostly to proc first regeneration effect. Use any melee weapon you want, including chainsaws, just know that all of them will play differently due to different breakpoints. The only class that i can't recommend is the 100 damage one since it's too slow and extra damage it provides is useless on Brawler.

# CUSTOM PERK - Speed Junkie:

| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Speed_Junkie.png) |
| -------- |

### Summary
This is the ultimate "run and gun" perk deck, heavily favoring movement skills.    
Speed is your life.  
Moving provides you with adrenaline which provides bonuses to dodge, weapon swap speed, weapon reload speed, body armor piercing chance and interaction speeds. Kills fill up this meter as well, and also recover your stamina. You trade almost all of your health for a bit of armor, and you gain a little bit of armor and health when you dodge once a second. More damaged your armor is - more movement speed you get. Has an ability named "adrenaline spike" which is an RNG based temporary effect that gives you practical god mode and increased kill potential, but keep in mind that once it's over you are screwed if you are not in cover.

This deck is kinda difficult to get into, but it's really fun imo.

### Build(s) to try
Recommended skills: "Bullseye" and dodge skills. "Revitalized" skill activates after Speed Junkie's 7th card's armor regeneration skill, if you have no armor. This allows you to use "Revitalized" as a backup armor regen skill on dodge, while you have no armor, in case Junkie's 1 second cooldown is in effect. "Partners in Crime" can increase health enough to potentially avoid dying to snipers as often, makes the "Last Dash" ability last much longer, and helps with more armor. It does not provide enough armor to gain 2 tap armor with a suit for DS difficulty, so you'd have to go with a LBV and "Die Hard" pro combined with either "Iron Man" basic or "Frenzy" to get it.   

#### Overkilled and overstimulated (DS difficulty specific)
https://pd2builder.netlify.app/?s=C90-41ONc0-90gDh200g100&a=1&t=k&d=3  
Run and gun, but not really. Even if the deck is built to make you feel like you need to run all the time, you shouldn't really on DS difficulty, so sprint and shoot skills aren't included to specifically combat that "want" to move.   

Loadout to use:  
A 200 damage class assault rifle with a silencer. Focus concealment and accuracy, tho accuracy only needs to be >68, since "Overkill" aced allows your primary to reach 100 while it's active, however having it higher than 68 can allow you to nullify the full auto fire mode penalty and be more accurate without switching to single-fire, so it's up to you what your target accuracy is. A secondary shotgun with slugs to deal with shields and snipers. Any throwable you want. Any melee you want, but melee butt could be good for concealment. Keep total detection <5.

#### Chill run and gun (Death Wish and bellow difficulties)
https://pd2builder.netlify.app/?s=xa0-6d0-71W000l001G0500&a=0&t=k&d=3  
Run and gun. You can utilize "Running from Death" skill after revive to force armor regeneration to prolong survival after revive.   

Loadout to use:  
Akimbo SMGs in primary slot modded for both accuracy and stability, but favoring accuracy. Secondary SMG with AP ammo to deal with shields. SMGs can be replaced with pistols if you replace akimbo skills in the Gunslinger sub-tree of Fugitive for pistol skills and "Body Expertise" could be swapped for crits or "Revitalized". Any throwable and melee of your choice. Keep total detection <25. 

# CUSTOM PERK - Guardian:

| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Guardian.png) |
| -------- |

### Summary
Stand still to create an area. While inside of your area you (mostly) take less damage and quickly recover health. If you are outside of your area you take more damage and don't heal. Taking damage can cause a ricochet to happen, staggering whatever enemy fired at you. Automatically pick up ammo boxes from killed enemies if you are inside of your area to refill ammo and to also increase your ricochet chance. However you have no armor and you are really slow. Sometimes you just can't have everything.

### Additional tips
This is the ultimate camper perk. Snipers and LMG's are favored heavily, but do as you please. Your armor choice is irrelevant to your survival, but you should pick different armor based on the map that you play on - if you play on smaller sized maps, pick bigger armors to deal more free damage and cause staggers from the ricochet "Porcupine" perk card. Never use the suit, since it's always worse than the Light Ballistic Vest because of this perk card. All damage resistance skills are applied AFTER guardian clamps incoming damage, which means that you can still gain benefits and improve your survivability if you use damage resistance/absorption skills. The area itself also does not have a vertical limit, so it could be useful on heists like Panic Room.

### Build(s) to try
Recommended skills: "Hostage Taker" and/or First Aid Kits for health regen, tho FAK's are generally worse, "Partners in Crime" for more health, "Up You Go" for more health after being revived, "Inspire" for revives since getting to teammates is a struggle.

#### Sniper
https://pd2builder.netlify.app/?s=094X2V00410-9010-6p00&a=1&t=b&d=3  
Perfect for utilizing the Vantage point purchasable asset, with "Feign Death" helping you out if you go down. Do play out of cover and don't stand super still. Even tho you have a tanky perk, it's not god mode.  

Loadout to use:  
Thanatos or any 1600 damage class sniper for graze as primary. Any secondary sniper you prefer. If you don't have thanatos, north star secondary sniper would be most helpful against bulldozers. Use throwable axes/knives/cards against enemies who got close to you. Use any melee you prefer, but tazer ones would work best. Swap armor based on how much you are planning to move during the heist.

#### LMG
https://pd2builder.netlify.app/?s=0R0912005g0-61Y001000410350&a=1&t=2&d=5  
A less precise, suppressive fire alternative playstyle. More tanky than the sniper build, thanks to "Slow and Steady". Try to be as far away from enemies as possible, to gain the most from LMG's damage fall off changes, which make all LMG's deal more damage at further ranges, but don't get too far away from your teammates, as you don't have self revival options. Use first aid kits to either heal up when your health drops too low while moving around, or just deploy one while already inside of your area for even easier health upkeep. Do take into account that FAK's now only heal you for 50% health. Use remaining 3 skill points as you wish.  

Loadout to use:  
Any LMG primary of your choice. Any pistol as secondary, since you can swap to and from them quickly, while having a reliable mid range weapon, tho 250+ damage would probably work best. Any melee and throwable of your choice.

# COPYCAT (4/5):

|  | Updated cards - 1, 3, 5, 7, 9 (every single copy) |
| -------- | -------- |
|  Vanilla | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_first4_vanilla.png)  |
|  Gilza | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_first4.png)  |

Info on all the 9th card replacements (including 3 new ones from custom perks) are further bellow.

### Changes Summary
Copycat overall is a really good deck, but amount of health you gain from it is too high. Gaining 3 tap health on DS with a 2 second invulnerability by just having a joker is a bit too good, considering some options you can get from the 9th perk card copies, so some of the neutral aspects (non-copy parts) of the deck were nerfed.  
- Choose a boost for cards 1,3,5,7: Health bonus is reduced from 20% to 15%, to make 3 tap health builds on DS harder to get. Armor and dodge bonuses unchanged. Crouch and bag movement speed bonus was unchanged, but this bonus now also allows to carry more total ammo. This is a niche upgrade, but can be sometimes useful, when you just simply don't need other upgrades.
- Card 1: Identical
- Card 3: Identical, but the heal bonus is different when using "Bullseye" skill. This was done in such a way because both of these skills share a cooldown in the code. It is possible to split these timers, but if i did so, all infoHUD's out there will be broken and display incorrect information. This way infoHUD's wont be broken and overall amount of healing per minute is the same, even though you could argue that this will lead to slightly less healing since you can't always activate this skill after it's cooldown is over, but that's a small price to pay considering other buffs this perk got.
- Card 5: Identical
- Card 7: Updated the invulnerability effect to activate how you would assume it would activate in vanilla. In vanilla this skill can activate even if your armor is full, potentially wasting the cooldown. Additionally, in vanilla, you can take enough damage for this skill to activate, but you would still go down because your health reached 0 before the skill was activated. Now there is a safety net for this effect, limiting you to just 1 health in such scenarios. To compensate slightly, this cooldown was increased from 15 to 20 seconds.

### Additional tips
Focus on keeping your health above 50% threshold to be able to trigger the invulnerability effect. If you are running 9th copies that don't provide you with additional healing, do not get yourself more health, unless you are using Hostage Taker, because 3rd card always recovers a flat amount of health, and it would be easier to get to 50% threshold from this healing if your max health is not increased.

### Build(s) to try
Recommended skills: "Bullseye", otherwise literally everything.  

#### Brawler copy
https://pd2builder.netlify.app/?s=0H000100811Q380-62h1i00g100&p=m&c=3-41&a=0&t=h&d=03  
A unique version of copycat that is not available in vanilla. Use Brawler's 9th copy (23/25), and stack all neutral "pick a boost" cards for dodge (3/4). Brawler copy card will provide you great armor gating, while having standard armor recovery rules, but you need to actively use melee for best potential gating stacking. This benefit + dodge + health invulnerability provides a really fun, even if not the most powerful, playstyle.   

Loadout to use:  
200 damage class silenced Assault Rifle primary focused on accuracy and concealment, and a 100-200 damage class silenced SMG secondary focused on stability. Either primary or secondary can use an AP kit or AP ammo against shields. Any melee and throwable of your choice. You can use either Doctor bags or Ammo bags as your primary deployable, since both are maxed out. Keep total detection <25.

### 9th card copies
Replaced mimicking card's name to always be the name of the copied perk deck, instead of showing the name of the card from the perk deck you are copying. On top of the fact that this is confusing because you simply can't know all of their names, they are also not always correct, because sometimes a mimicking 9th card can combine bonuses of multiple cards of a perk deck with multiple different names.  
In the same way, mini-icon from the perk deck you are copying will always be whatever the 9th card's icon of that perk is, instead of being based on whichever card of the perk deck you are copying, since this is the icon you normally see in the inventory screen for selected perk deck.

### 9th copy - Crew Chief
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Crew_Chief.png) |
| -------- |
| This card now provides highest damage resistance of all 9th card copies while providing additional team buffs. |

### 9th copy - Muscle
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Muscle.png) |
| -------- |
| One of a few ways to get 3 tap health on DS for copycat, if combined with Partners in Crime skill. Passive health regeneration added for improved health upkeep, but total amount is lower than muscle itself. |

### 9th copy - Armorer
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Armorer.png) |
| -------- |
|  Similarly to vanilla anarchist 9th card copy now provides a damage invulnerability window, at a longer cooldown than the original perk, but shorter than the Anarchist copycat. |

### 9th copy - Rogue
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Rogue.png) |
| -------- |
|  Dodge deck copy now provides dodge bonuses. Technically slightly worse than best in slot dodge in vanilla copycat, but improved invulnerability trigger compensates this change. |

### 9th copy - Hitman
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Hitman.png) |
| -------- |
|  Now copies first 2 cards from reworked hitman. New recovery is higher, but is now temporary instead of fully passive. Stability penalty is identical, since vanilla's -16 is incorrect, and it's actually -8. |

### 9th copy - Crook
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Crook.png) |
| -------- |
|  Crook's effects were indirectly buffed by artful dodger sub tree in ghost, so no new survival effects are needed. This is the only 9th copy card that provides improved AP bonus. |

### 9th copy - Burglar
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Burglar.png) |
| -------- |
| Allows to run LBV with same dodge values as 2 Piece Suit, and allows to create low detection builds easier. Dodge removed, since this is not the key bonus of Burglar. |

### 9th copy - Infiltrator
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Infiltrator.png) |
| -------- |
| The is the only copy card that allows you to deal extra damage with melee weapons. Additional healing is on the stronger side compared to other healing copy cards, allowing for improved sustain, at relatively low risk.  |

### 9th copy - Sociopath
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Sociopath.png) |
| -------- |
| No changes. |

### 9th copy - Gambler
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Gambler.png) |
| -------- |
| Copies first card of reworked gambler, while also providing the ammo share aspect of the perk, to make copy-gambler actually have some supportive capabilities for the team. |

### 9th copy - Grinder
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Grinder.png) |
| -------- |
| Strongest (potential) health regeneration of all copy cards, so regen itself was unchanged. Health bonus removed to remove 3 tap health on DS. Weapons with DOT effects recommended. |

### 9th copy - Yakuza
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Yakuza.png) |
| -------- |
| All bonuses are now only active while bellow 50% health to improve survivability while bellow the invulnerability threshold. You basically play without bonuses while above 50% health, but have the Copycat invulnerability available, and after it's triggered and your health drops, you gain new bonuses to sustain yourself until you get back to >50% health threshold. |

### 9th copy - Ex-president
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Ex-president.png) |
| -------- |
| Identical to vanilla, doesn't provide any rework related bonuses. Allows for 3 tap health on DS if combined with "Partners in Crime" skill. |

### 9th copy - Maniac
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Maniac.png) |
| -------- |
| Similar to vanilla, since copies are for the same cards as vanilla - first and second. For explanation on why and how first card was reworked, go to maniac tab. Allows for 3 tap health on DS at ~40% stacks. |

### 9th copy - Anarchist
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Anarchist.png) |
| -------- |
| The cooldown was slightly buffed because armor gating is now better on heavier armors with the new anarchist. |

### 9th copy - Biker
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Biker.png) |
| -------- |
| Copies only the first card, just like in vanilla. For details on first card's updates go to the Biker tab, but as TLDR: it has more reliable armor gating now. To compensate said improvements, regenerative bonuses were sligtly nerfed. |

### 9th copy - Kingpin
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Kingpin.png) |
| -------- |
| No changes. |

### 9th copy - Sicario
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Sicario.png) |
| -------- |
| No changes. |

### 9th copy - Stoic
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Stoic.png) |
| -------- |
| Copies the first card, but with an even further reduced damage split. With newly reworked invulnerability it is still one of the strongest options for copycat. |

### 9th copy - Tag Team
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Tag_Team.png) |
| -------- |
| Copies the first card. Same as vanilla, now has no LOS requirement and gets more effect duration increase per kill. One of the better healing options for copycat. |

### 9th copy - Hacker
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Hacker.png) |
| -------- |
| Copies the first card with cooldown nerfs. |

### 9th copy - Leech
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Leech.png) |
| -------- |
| Copies the first reworked card fully + gets the cooldown reduction of 10 seconds on teammate revive, self revive, and after the Ampule effect is over if a teammate was revived during the effect. Overall great option for semi god mode for difficulties bellow DS, and on DS should be used to either heal up in a pinch, or to revive a teammate while under affect to heal after effect is done. Keep in mind that if your health reaches 0 during the effect you will go down, unlike fully upgraded Leech. |

### 9th copy - Brawler
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Brawler.png) |
| -------- |
| Best armor gating option if you use melee weapons, which does not provide any additional healing/sustain bonuses. If you don't use melee, having 1 stack of regeneration active is also decent, since it can armor gate about as often as some anarchist armor options, but it doesn't provide a damage invulnerability bonus. |

### 9th copy - Speed Junkie
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Speed_Junkie.png) |
| -------- |
| Highest amount of bonus dodge you can get from copycat cards, but it's really difficult to reach and upkeep, while also limiting armor regeneration. |

### 9th copy - Guardian
| ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Perk_Images/Copycat_9_Guardian.png) |
| -------- |
| One of the strongest health healing options which doesn't provide 3 tap health, slows you down, and makes interactions slower. Good option for smaller sized maps. |

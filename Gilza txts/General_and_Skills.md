[Link to the ModWorkshop page.](https://modworkshop.net/mod/39854)

[Link to the latest Patch Notes.](https://github.com/irbizzelus/Gilza/releases)

[Link to the Perks Info page.](https://github.com/irbizzelus/random-noncode-stuff/blob/main/Gilza%20txts/Perks.md)

[Link to the Weapons Info page.](https://github.com/irbizzelus/random-noncode-stuff/blob/main/Gilza%20txts/Weapons.md)

<p align="right"> Use this icon to select the section you are looking for: <img width="286" height="71"  src="https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/main/Gilza_pics/headings_icon.png"> </p>

Information is up to date with Gilza version: 3.0

Mod originally inspired by [IREnFIST](https://modworkshop.net/mod/28585)    

# Welcome to Gilza  
("Gilza" is a Russian word for "Bullet casing")  
A Payday 2 weapons/skills/perks rebalance/overhaul. All changes made by this mod are only available to the player who has it installed, without affecting gameplay for other players. It works in online lobbies regardless of if you are client or host.    
Supports sync between Gilza users, allowing for some features to function better.    
Supports English and Russian languages. 

### How difficult is this rebalance?
This rebalance is <ins>**not trying**</ins> to make the game easy. It was made by me - for me, and i consider myself a pretty decent FPS player. If you think of yourself as an average/casual player, you may find some of the tweaks too difficult for you.

### Main goals of this rebalance:
* Make **__ALL__** weapons equally viable across all difficulties - this includes nerfing over-performing weapons.
* Update damage increasing skills to make players rely on them less.
* Provide players with more fun skill/perk combinations for improved build vareity.
* Make every skill and perk useful/less situational.

# General Rebalance overview
Detailed information on [weapon](https://github.com/irbizzelus/random-noncode-stuff/blob/main/Gilza%20txts/Weapons.md) and [perk](https://github.com/irbizzelus/random-noncode-stuff/blob/main/Gilza%20txts/Perks.md) changes can be found on pages dedicated to them. Perk page includes ready-to-play builds, as well as breakdown of 3 new custom perk decks.   
On this page you can find general and skill related changes this mod makes, including reasons for most of them.

### Enemy changes
All enemies will now have same amount of health on all difficulties.  
New health values are similar to vanilla Death Wish difficulty, and can be found in the table bellow.  
This is one of a few changes that makes combat easier and a bit more forgiving, since bodyshots mostly deal more damage.  

| Enemy type | Health |  Headshot multiplier | Proj. Explosive damage mul* |
| -------- | -------- | -------- | -------- |
|  Light Swat | 500 | 2 | - |
|  Heavy Swat | 900 | 2 | - |
|  Street cop/Sniper | 250 | 2 | - |
|  Shield | 500 | 2 | - |
|  Medic/Tazer/Marshal sniper | 1250 | 2 | 0.69 |
|  Marshal shield pre-brake | 900 | 2 | - |
|  Marshal shield post-brake | 2500 | 2 | - |
|  Cloaker | 1540 | 2.8 | 0.42 |
|  Bulldozer | 12000 | 6 | - |
|  Headless Bulldozer** | 12000 | 1 | - |
|  Minigun Bulldozer | 24000 | 6 | - |
|  Cpt. Winters | 4000 | 4 | - |

\* - while using projectile explosive weapons like grenade launchers (but not bows/crossbows), lobby host handles damage calculations for those explosions. Due to the difference between vanilla and Gilza's healthpools this could lead to a situation where certain enemies would die faster if you are hosting with Gilza, than if you were to play as client with a host who is running vanilla. To eliminate this issue, explosive damage multipliers were added to some enemies for the host who is running Gilza, to make time to kill and kill breakpoints same across host/client play.    
\** - only takes half damage from bullets, to compensate new increased weapon damage. Health unchanged to avoid issues with explosive weapon damage sync.    

All Bulldozers on Death Sentence difficulty have 2x health.  
Bosses have different levels of health, headshot multipliers and melee resistances, resembling their stats as close to vanilla as possible.  

### Skill & Perk adjacent global changes
<ins>Melee damage rework</ins>  
Melee weapons now deal % damage - if your melee has 35 damage, it will deal 35% of enemy's health in one hit. Some enemies are exceptions to this rule.

<ins>Baseline upgrages & tweaks</ins>  
- By default, regardless of equipeed skills, perks and weapons, all weapon swap speeds are sped up by 50%. This is done to incentivize players to use both of their weapons proactively more often, as Gilza's ammo economy is extremely harsh if played otherwise.
- Ammo pick up rates for standard and throwable weapons now scale with equipped armor (suit/ictv etc), with bigger armors providing more ammo per pickup. This should help low movement armors with ammo pickups.
- While hosting a lobby (either online or offline) Team AI bots will now drop less ammo boxes from their kills. Every kill they get now has a 25% chance to drop ammo whenever you have 3 bots, 50% at 2 bots, and 75% at 1 bot. This only affects Team AI, and does not affect converts and sentries. This should make ammo accessibility in offline games feel close to online games, so that the disparity between the 2 would not be as drastic.
- Shooting at boards and planks can sometimes prevent damage to the planks, to make them effectively harder to break with your own weapons. Note that this prevents damage interaction completely, so bullet decals do not appear either. Chance to deal damage scales with raw weapon damage.

<ins>Damage resistance</ins>  
Damage resistance skills are now additive instead of multiplicative.  
In vanilla, if you have two 30% damage resistance skills, they would give you 100% * 0.7 * 0.7 = 49%, so 51% total damage resistance, while Gilza would allow for full 60% total damage resistance in this case. Vanilla approach especially hurts if you are trying to stack multiple damage resistance skills.

With Gilza's system there's only 1 problem that needs to be solved: max resist getting close to and over 100%. In vanilla it's impossible due to endless multiplications, but with Gilza's approach it would be possible. So to compensate, maximum possible damage resistance value was added: 60% for Death Wish and lower difficulties, and 75% for Death Sentence.    
Maximum damage resistance can only be overwritten if a singular damage resistance skill has higher DR than the allowed maximum. For example "Painkillers" skill would still provide it's 80% damage resistance, even if your maximum DR is normally 60%.

This change allows you to calculate damage resistance and breakpoints (mostly for Death Sentence difficulty) easier.

<ins>Critical hits</ins>  
Critical hits will now always deal 2.25x damage, instead of multiplying your damage by enemy's headshot damage multiplier. This change effectively buffs them, since most enemies you are dealing with now have a 2x multiplier. This does however nerf crits against bulldozers, which was the main reason for this change. The only exception to this rule are enemy turrets that take 10x damage from crits, to match vanilla behaviour.

### Additional QOL features
* Vehicle FOV was changed from base 75 to 90 - you can change it in mod options in game.
* While charging your melee weapons new melee UI will appear showing your charge amount and damage in %. This can be tweaked or disabled in Gilza's mod options.
* You can spoof Gilza's custom perks, to avoid getting auto kicked in higher difficulty public lobbies, since some players are purists and can not comprehend any rebalance mods. This option can be disabled in Gilza's mod options.
* You can reset your perk progression to re-acquire perk decks, allowing you to try new custom perk decks without grinding XP to unlock them. This option does not reset amount of perk points you have already earned.
* While purchasing weapons on the blackmarket, they can now be sorted by their damage classes, either in ascending or descending order. This option can be disabled.
* VanillaHud Plus's buff list (infoHUD feature) is supported for all major skill updates that Gilza makes, allowing tracking of cooldowns for new skills.

-----

# Skills  
*Some skills had their icons and names updated to match new functionality better.*  
<ins>**__Important for section bellow:__**</ins> Right click on images to view them in full size by opening them in a new tab if you are having trouble reading them.

[VanillaHud Plus](https://modworkshop.net/mod/25629) is supported for all major skill updates that Gilza makes, allowing you to track cooldowns and such. To tweak VHUD+'s buff list for new skills, go to Gilza's mod options.

### Skills Legend
![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Skills%20legend.jpg)

### Mastermind - Medic

| Tier level | Skill | Description |  Summary and/or reasons for the change(s) |
| -------- | -------- | -------- | -------- |
| Tier 4 | Inspire | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Mastermind/Inspire.png)  |  Basic version of "Inspire" is barely used, unless you either enjoy shouting at other people to move the fuck up, or a teammate is carrying a heavy objective bag. Now that you also get a smaller bonus on yourself when this skill is used, you should be incentivized to use it more often. |
| Tier 1  | Combat Medic | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Mastermind/Combat_Medic.png)  | Vanilla's healing bonus has an issue where bonus healing is based on healing amount, instead of player's health, leaving players with just 3% bonus health if played on Mayhem difficulty and above. To avoid this problem and to keep the idea of a "Combat Medic", this skill will now help you survive after completing a revive, by providing you with self-sustain. Basic version of the skill no longer provides damage resist to self after being picked up since this skill is only suppose to help teammates. |

### Mastermind - Controller

| Tier level | Skill | Description |  Summary and/or reasons for the change(s) |
| -------- | -------- | -------- | -------- |
| Tier 3 |  Stockholm Syndrome | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Mastermind/Stockholm_Syndrome.png) | A new panic causing upgrade which you can make stronger by killing either cop or civilian hostages. The obvious downside of this upgrade should be compensated by vanilla Aced Stockholm upgrade, if you ever get into custody. |
| Tier 2   | Confident | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Mastermind/Confident.png) | Now focused more on civilian control. Vanilla's pro version was moved to the "Joker" skill to make maxed out convert set up slightly less expensive. |
| Tier 2   | Joker | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Mastermind/Joker.png) | Gained "Confident"'s additional convert skill to make sides of this sub-tree make a bit more sense. The 35% damage penalty is just a better description, since that's how it works in vanilla. Ability to get jokers moved to "Forced Friendship" |
| Tier 1  | Forced Friendship | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Mastermind/Forced_Friendship.png) | Aced version was always extremely bad for it's cost, so now it's cheap. By moving the ability to get jokers here, making builds with minimal convert investment is now slightly more expensive, since they always provide great benefits. |

### Mastermind - Sharpshooter

| Tier level | Skill | Description |  Summary and/or reasons for the change(s) |
| -------- | -------- | -------- | -------- |
| Tier 4 | Graze | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Mastermind/Graze.png)  |  Graze is a skill that is way too powerful in vanilla if used correctly/stacked with DPS skills, so it's power was brought down, but in a twisted way. This rework now allows for much easier collaterals in situations where enemies stack up together, however with each new enemy hit the damage they take also gets reduced. This skill is still most effective with sniper rifles, since most of them deal extremely high base damage, but allowing AR's and SMG's work with this skill allows for greater build variety, even if these weapon categories require additional damage skills to be effective with Graze. Note that unlike vanilla version, you are now incentivized to aim for the enemy closest to you, so that enemies behind the target are more likely to get grazed, instead of incentivizing aiming for an enemy who stands as far away from you as possible to graze everyone between you and the target, like it does in vanilla. |
| Tier 3 |  Body Economy | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Mastermind/Body_Economy.png) | Similarly to vanilla this skill will now provide reload bonuses, but they are now harder to achieve. Ability to reload your other weapon after a kill was kept, since reload bonus only disappears after a kill, after a reload. Ammo bonuses for bodyshots were added to make this skill a bodyshot alternative for "Ammo Efficiency" skill which is focused on headshots, and to allow for "Graze" kills to give you some extra ammo. |
| Tier 2   | Designated Marksman | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Mastermind/Designated_Marksman.png) | Now has a new recoil bonus which is meant to favor Gilza's new weapon recoil and firing in bursts. Additionally, because having increased zoom is not something that you might always benefit from, an ability to tweak the zoom level was added in place of increased zoom upgrade - you can now customize zoom on-the-go mid game. Don't forget to setup keybinds for this to function. |
| Tier 2   | Slow and Steady | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Mastermind/Slow_And_Steady.png) | New damage resistance upgrade for either a slower playstyle, or for more fluid gameplay while using bipod'able weapons. |
| Tier 1  | Stable Shot | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Mastermind/Stable_Shot.png)  | Simplified. |

### Enforcer - Shotgunner

| Tier level | Skill | Description |  Summary and/or reasons for the change(s) |
| -------- | -------- | -------- | -------- |
| Tier 4 | Overkill | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Enforcer/Overkill.png)  |  This skill is not required anymore to effectively use shotguns, so it gained a reload speed bonus. Damage was reduced, but it still allows for new damage breakpoints for most shotgun types. Duration was reduced to compensate buffs of the new Aced version, which now allows all weapons to gain benefits from skills that normally only apply to shotguns. With this change spending 28 points to get to overkill aced will no longer feel as wasteful, since all the skills that you've unlocked now apply to whatever weapon you choose to combine with overkill. |
| Tier 3 |  Blast Away | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Enforcer/Blast_Away.png) | Magazine increasing skill from vanilla skill "Close By" was reworked into this one - giving a chance to fire a shot for free should effectively make it a magazine increasing upgrade usable by any shotgun type. Even though magazine bonus itself would now on average be lower, you now get better ammo economy with it. |
| Tier 3  | Fearmonger | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Enforcer/Fearmonger.png) | Aced version now provides a similar panic effect to "Saw Massacre" while using Shotguns with a high threat stat. Speed boost for killing a panicking enemy can be received with any weapon. Note that not every panicking enemy will trigger the boost, but only a specific "full panic" animation. I recommend using the pop up notification to figure out how it looks, you can disable it after. |
| Tier 2   | Shotgun CQB | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Enforcer/Shotgun_CQB.png) | ADS speed bonus was moved to "Shotgun Expert". To compensate lack of interesting upgrades, a new one was added allowing user to instantly kill non special enemies with the melee butt. This is a thematic upgrade which allows for a fun gameplay loop, but limitation to the melee weapon provides a clear disadvantage, limiting your potential damage with melee. This is the kind of upgrade you might not wanna play into, even if you have it equipped.  |
| Tier 2   | Shotgun Expert | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Enforcer/Shotgun_Expert.png) | Increased damage is no longer needed - now provides stability and ADS bonuses.  |
| Tier 1  | Underdog | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Enforcer/Underdog.png)  | In vanilla this skill is based on enemies that are currently targeting you. This has some issues in online play, so this mechanic was replaced with a LOS (line-of-sight) check between you and the enemy. Additionally, in vanilla this skill is active for 7 seconds, then always has a cooldown of at least 1 second, and then it only checks for hostile enemies once every second to activate this skill again (for 7 seconds). This mechanic was also replaced, such that checks for enemies can now happen even while the skill is already active, allowing you to have this skill constantly, if you have enough enemies within your LOS, while also making checks for enemies happen every 0.04 seconds, so there is effectively no cooldown to this skill. To compensate, lingering duration was reduced to 5 seconds. Damage bonus was reduced to 10% to compensate new weapon damage stats. |

### Enforcer - Tank

| Tier level | Skill | Description |  Summary and/or reasons for the change(s) |
| -------- | -------- | -------- | -------- |
| Tier 3  | Shock and Awe | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Enforcer/Shock_and_Awe.png) | Basic version got a clarification about self stacking. Aced version now provides actual values for the knock down chance in the description. The chance itself was also made much easier to increase, as in vanilla the rules are the same, but in order to get max chance of 40% you would need to get 2000 damage with a weapon, making it extremely difficult to increase the total chance beyond ~25%. The damage that the skill takes is also no longer based on final damage, but on raw damage of the weapon. This was done for consistency, as for example crits in vanilla never affect weapon damage value for this skill, and also because the chance itself is easier to increase by simply using higher damaging weapons that can reach the maximum threshold. |
| Tier 3  | Bullseye | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Enforcer/Bullseye.png) | "Bullseye" Aced was always a skill that you shouldn't really ever use, outside of some Anarchist builds. Now aced version has a shorter cooldown to allow for more armor gating. Amount of armor recovered per skill activation was also untouched, so total amount of armor gained per minute was slightly increased. |
| Tier 2   | Die Hard | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Enforcer/Die_Hard.png) | Damage resistance was reduced to compensate new damage resistance stacking mechanics (mainly for the "Combat Medic" + "Die Hard" combo, making it have identical damage resistance to vanilla combo)  |
| Tier 2   | Transporter | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Enforcer/Transporter.png) | Basic effect was moved to neutral perk deck card #8, so this skill was compensated by allowing you to sprint with any bag, and moving vanilla aced upgrade into basic. |

### Enforcer - Ammo specialist

| Tier level | Skill | Description |  Summary and/or reasons for the change(s) |
| -------- | -------- | -------- | -------- |
| Tier 4 | Fully Loaded | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Enforcer/Fully_Loaded.png)  |  Ammo pick up amount was slightly reduced to compensate the new effect - any time an ammo pack is picked up the user now gets "Bulletstorm" effect for 1 second. This should provide a fun gameplay experience, as vanilla version is simply boring for it's cost, even if it was effective. Since you now can pick up grenades without "Fully Loaded", grenade pick up upgrade you gain with this skill was improved relatively to vanilla. Grenade pickup values are also amount based now instead of RNG based to make individual grenade balancing easier. |
| Tier 3 |  Extra Lead | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Enforcer/Extra_Lead.png) | Bonuses swapped since aced version in vanilla provided less value than basic. This also slightly buffs ammo bags if you want to use them as secondary deployable with "Jack Of All Trades" skill. |
| Tier 3  | Saw Massacare | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Enforcer/Saw_Massacare.png) | Aced version now provides ammo pick up for the saw, making it more combat viable. This is the only ammo pick up in the game that always stays the same, regardless of any other skills/perks that adjust ammo pick up rates. |
| Tier 2  | Bulletstorm | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Enforcer/Bulletstorm.png) | Grenade and rocket launchers no longer provide infinite ammo on use, but instead allow to fire directly from the ammo reserves. This was done mostly to combat Commando rocket spam, but it also helps balance all other grenade launchers, by making them rely more on ammo pickups, instead of this skill. |

### Technician - Engineer

| Tier level | Skill | Description |  Summary and/or reasons for the change(s) |
| -------- | -------- | -------- | -------- |
| Tier 4 | Tower Defense | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Technician/Tower_Defense.png)  |  Running 4 sentries is now cheaper to compensate new ammo economy. Aced version is an extremely powerful upgrade, especially for DS difficulty, where sentries can break constantly. Keep in mind that reckless sentry placement will eat through your ammo supplies, so you still have to play smart. Trading overall sentry DPS for more reliable sentry upkeep may or may not be worth to you, so don't always grab aced version of this skill, if you want to max out your sentries. |
| Tier 2   | Little Helper | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Technician/Little_Helper.png) | Moved sentry skills around from tier 1 and tier 2 skills to make sentries overall cheaper to run. You can now gain maxed out sentries by only investing into the left side of this sub-tree.  |
| Tier 2   | Gun Oil | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Technician/Gun_Oil.png) | New skill which provides a DPS bonus if you decide to run "Jack Of All Trades" above it. Unlike usual DPS skills, this one does not affect ammo economy, since you do not gain more damage per bullet, but just rate of fire increase. |
| Tier 1  | Third Law | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Technician/Third_Law.png)  | Moved sentry skills around from tier 1 and tier 2 skills to make sentries overall cheaper to run. You can now gain maxed out sentries by only investing into the left side of this sub-tree. |

### Technician - Breacher

| Tier level | Skill | Description |  Summary and/or reasons for the change(s) |
| -------- | -------- | -------- | -------- |
| Tier 4 | Fire Trap | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Technician/Fire_Trap.png)  | Maximum duration of every firetrap is now 10 seconds longer, providing you up to 140 extra seconds of burn time per heist, if you have 14 trip mines. Increased range also makes them a more effective area denial tool. I'd love to make this deployable even better somehow, but because this mod is designed to function with vanilla players without issues, this is the best that can be done. |
| Tier 3 |  Kickstarter | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Technician/Kickstarter.png) | Aced version can now repair drills/saws 50% faster, to avoid situations where this skill's chance to repair fails, and it does nothing for the whole heist if you get unlucky enough. |
| Tier 1  | Hardware Expert | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Technician/Hardware_Expert.png)  | Basic version's drill/saw repair speed bonus nerfed from 25% to 15%, because this skill was providing too much value for just 1 skill point. |

### Technician - Oppressor

| Tier level | Skill | Description |  Summary and/or reasons for the change(s) |
| -------- | -------- | -------- | -------- |
| Tier 4 | Body Expertise | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Technician/Body_Expertise.png)  |  More supported weapon types added. Basic version now allows you to deal full headshot damage on most enemies, if you have lazy aim. This is fine since new ammo economy is extremely tough even if you never miss headshots, and damage difference between bodyshots and headshots is not as significant with new headshot damage multipliers. Aced version now allows to pierce enemy body armor if your AP chance has failed, but with reduced damage, similarly to new Surefire, while also providing a new DPS skill option which has a few specific breakpoints it can work well with. Note that hitting enemies on the head and body with aced version deals same damage. |
| Tier 3 |  Lock N Load | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Technician/Lock_N_Load.png) | In vanilla you get more reload speed on a smaller magazine weapon, even though they already generally have faster reload speeds. Instead, this skill now provides higher reload bonus the longer you have been firing your weapon, while also allowing you to refill ammo directly into your magazine on successful hit sprees, which allows you to fire for longer before reloading, making this skill a new ammo economy and magazine size improving skill, in addition to being a reload booster. Additionally the reload bonus is now saved if you swap weapons for better gameplay feel. |
| Tier 3  | Surefire | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Technician/Surefire.png) | Aced version now provides a passive AP chance for enemy body armor, and also a failsafe in case this chance fails - if AP chance fails you can still penetrate enemy body armor, but such shots have a 50% damage penalty. This is a compensation for the generally better weapon efficiency with bodyshots, and also a really good option to combine with other new AP chance skills. Or it can be combined with new "Body Expertise" aced version to practically nullify the 50% damage penalty. |
| Tier 2   | Shockwave | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Technician/Shockwave.png) | Instead of staggering the enemy you are currently shooting at, this skill will now stagger enemies close to the target you are shooting at, to allow fully automatic weapons to have an area-of-effect crowd control option, which synergizes best with lower damaging weapons, since stagger chances are triggered on every hit, and only scale with weapon threat. |
| Tier 2   | Fire Control | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Technician/Fire_Control.png) | This skill in vanilla is improving your hip-fire weapon handling, where the Pro version is useless due to the fact that it was just applying a 1.2x multiplier to accuracy, which is much worse than a flat accuracy buff from the basic version. Now this skill removes Gilza's new hip-fire handling penalties, allowing for the same run and gun playstyle, but at a higher cost.  |
| Tier 1  | Steady Grip | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Technician/Steady_Grip.png)  | Simplified. |

### Ghost - Shinobi

| Tier level | Skill | Description |  Summary and/or reasons for the change(s) |
| -------- | -------- | -------- | -------- |
| Tier 2   | Cleaner | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Ghost/Cleaner.png) | Bodybag asset was split from "Insider Assets" and moved here along with civilian cleaner costs to make this skill make more sense.  |
| Tier 2   | Awareness | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Ghost/Awareness.png) | Spotter and spycam assets were split from "Insider Assets" and moved here to make this skill make more sense. Made the auto-scan feature for stealth more expensive, since it's really useful.  |
| Tier 1  | Inside Man | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Ghost/Inside_Man.png)  | Insider assets like keycards and better getaway driver are viable for loud, not just stealth, so if you want to run it for loud builds, it's now super cheap at just 1 skill point instead of 7. This skill is the only one in this tree which is viable in loud now. |

### Ghost - Artful dodger

| Tier level | Skill | Description |  Summary and/or reasons for the change(s) |
| -------- | -------- | -------- | -------- |
| Tier 4 | Revitalized | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Ghost/Revitalized.png)  |  New skill which will help most dodge builds by providing extra dodge whenever armor is broken. Basic version is meant to be used with high dodge perks like Rogue, while aced is helpful for mid dodge decks like Gambler and Crook. |
| Tier 3 |  Sneaky Bastard | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Ghost/Sneaky_Bastard.png) | This is exactly the same skill from vanilla, but it's now cheaper at tier 3 instead of tier 4. Vanilla's "Dire Need" skill's functionality was moved to "Backfire". |
| Tier 3  | Backfire | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Ghost/Backfire.png) | Basic version is vanilla's aced "Dire Need" skill, slightly nerfed because its cheaper. Aced version is vanilla's "Shockproof" aced skill combined with a new electric bullets upgrade, which you get after being electrified. You can now roleplay the tazer :) |
| Tier 2   | Parkour | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Ghost/Parkour.png) | Basic version's 10% movement speed was moved to general/neutral perk cards, so new functionality was added. Basic version got better jumping heights, and aced got "lethal fall damage immunity" and reload canceling. Even though fall damage immunity sounds like it would be rarely useful, it's a fun upgrade to have on some heists. Being able to cancel reloads is a QOL feature which "run and reload" skill desperately needed, and making reloads cancel'able under any circumstances makes this skill viable even if you do not need other movement upgrades. |
| Tier 1   | Duck and Cover | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Ghost/Duck_And_Cover.png) | You might think that there's no changes here, but you'd be wrong. Aced version of the skill claims to provide a 15% dodge bonus while on the zipline, however this bonus is never actually given to the player in vanilla. This is an issue of the upgrade missing from the skill, as the functionality for this skill exists in the game files, it was just never added to this skill properly. Gilza fixes this. |

### Ghost - Silent killer


| Tier level | Skill | Description |  Summary and/or reasons for the change(s) |
| -------- | -------- | -------- | -------- |
| Tier 4 | Unseen Strike | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Ghost/Unseen_Strike.png)  | Updated this skill's activation trigger. In vanilla, you need to wait for the buff effect to end, then get shot, then wait for 4 seconds in cover, and only then you would activate it again. Now you can "become eligible" for an activation by avoiding damage after being shot even during the effect duration, which will automatically enable the effect after it ends. To compensate this ease of activation, required "no damage taken" window was increased to 6 seconds, and a cooldown was added between repeated skill activations, of 6 seconds. This skill is now much more reliable to activate, so it's potential up-time is overall improved (unless you've used info-huds in vanilla with explosive shotgun shells for self damage). |
| Tier 3  | Low Blow | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Ghost/Low_Blow.png) | Effectiveness was improved against all enemies, except for bulldozers against whom effectiveness is worse, thanks to the new critical hit damage multiplier. Also allows for new breakpoints with certain weapon damage classes. |
| Tier 2   | The Professional | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Ghost/The_Professional.png) | On top of vanilla effects you now gain up to 50% total AP chance against enemy body armor. Good skill if you want to have an option for bodyshots, and it also combines well with "Surefire" aced, and some perks that provide AP chance. |

### Fugitive - Gunslinger

| Tier level | Skill | Description |  Summary and/or reasons for the change(s) |
| -------- | -------- | -------- | -------- |
| Tier 4 | Bottomless Pockets | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Fugitive/Bottomless_Pockets.png)  |  New skill which provides increased ammo capacity for small-caliber weapons and improved ammo pick up, especially for secondaries, and works with both sides of this sub-tree. |
| Tier 3 |  Trigger Happy | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Fugitive/Trigger_Happy.png) | Now combines effects of conditional "on-hit" pistol skills "Desperado" and "Trigger Happy" into one skill, to make left side of this tree focused on pistols. Overall effectiveness of these bonuses was reduced to compensate. Aced bonus allows you to use single fire mode pistols in a practical full auto mode. Since this is a single-fire mode which your character automatically handles for you, this is still considered single fire. Ace'ing this skill also makes full auto fire mode inaccuracy penalties no longer apply to your pistols. |
| Tier 3  | Double Trouble | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Fugitive/Double_Trouble.png) | New skill which provides handling and other statistical bonuses for akimbo weapons, to make right side of this sub-tree focused on akimbo weapons. |
| Tier 2   | Swift Hands | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Fugitive/Swift_Hands.png) | Magazine capacity was removed to avoid confusion with revolvers. Rate of fire bonus was moved into new "Trigger Happy". Reload speed bonus was moved here from vanilla skill "Desperado", and a new offhand reload bonus was added allowing user to reload their primary while using their secondary pistol. This should improve pistols' "supportive secondary" role, since their DPS is lacking relative to other secondary options. |
| Tier 2   | Akimbo | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Fugitive/Swift_Hands.png) | Aced version now reduces the stability penalty a bit more, to make it not as lame. |
| Tier 1  | Equilibrium | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Fugitive/Equilibrium.png)  | All bonuses of this skill were buffed, ADS bonus was added and a player movement speed bonus while holding or using pistols was added. This was done to make pistols a more appealing secondary weapon option for a really cheap cost, since pistols on their own, without more expensive skills in this tree, are lacking in the DPS department. |

### Fugitive - Revenant

| Tier level | Skill | Description |  Summary and/or reasons for the change(s) |
| -------- | -------- | -------- | -------- |
| Tier 4 | Messiah | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Fugitive/Messiah.png)  | More of a QOL update to make using this skill easier by making player's bleedout health near-infinite, allowing them to always use their weapons while downwed. |
| Tier 3 |  Swan Song | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Fugitive/Swan_Song.png) | Improved skill's supportive capabilities by increasing it's duration and making the movement speed penalty temporarily ignore'able if another player is downed. Removed infinite ammo effect to make this skill less easy to use, due to new ammo economy, while still allowing this skill to be effective but providing a damage boost. |
| Tier 2  | Running From Death | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Fugitive/Running_From_Death.png) | Increased duration of bonuses and clamped them all together at the base level to improve skill's worth. Added new upgrades to the aced version to allow for, effectively, damage immunity after player was revived, regardless of armor type used, as long as they are sprinting. This allows players to reposition easily if they were downed in a bad spot, or to be used aggressively if "shoot while sprinting" skill is equipped. Being able to control the timer depletion also provides an interesting choice as to when and how to use this resource. Lastly, aced version now also reloads weapons after being revived to allow to get back into action quicker. |
| Tier 2   | Up You Go | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Fugitive/Up_You_Go.png) | In vanilla, "Up You Go" aced provides you 40% more health when revived. However, this bonus is applied to the healing bonus, instead of being based on player's max health. Because of that, you would only receive 14% health when revived with this skill instead of the expected 50%, while playing on mayhem and above, since you normally get revived with 10% health on those difficulties. New version provides a flat % bonus amount of your max health. 7 skill points for 4% extra health is dumb, thus the change. Basic skill's duration was increased slightly to provide better self sustain, since player downs are generally not happening super often. |

### Fugitive - Brawler

| Tier level | Skill | Description |  Summary and/or reasons for the change(s) |
| -------- | -------- | -------- | -------- |
| Tier 3 |  Counterstrike | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Fugitive/Counterstrike.png) | Added damage to successful counter-attacks to improve this skill's worth, and added a flat 2x multiplier to the aced version to make it a viable melee damage skill, since unlike other melee damage skills, this one is multiplicative and not additive. Instant swap away from melee can also help you finish the enemy off with your firearm. This skill is not recommended for use with chainsaw type melee weapons. |
| Tier 3  | Berserker* | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Fugitive/Berserker.png) | An overall nerf to make this skill not as reliable, by making the damage increase conditional and activating after an armor break instead of being passive. But, as an upside, you can now use healing skills to keep your health at 30% with "Frenzy" or more without it, to avoid being killed by snipers. Note that the temporary melee damage upgrade has no cooldown and always refreshes it's duration on armor break. |
| Tier 2   | Bloodthirst | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Fugitive/Bloodthirst.png) | Swapped basic and aced versions around to make the cost of upgrades make more sense, since increased melee damage allows to deal with Bulldozers easier. Max stack amount and damage per stack were updated to match new melee damage, and reload boost was nerfed slightly to compensate it's new placement in the basic version of the skill. |
| Tier 2   | Martial Arts | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Fugitive/Martial_Arts.png) | New skill to make your melee weapons feel much more fluid and better to use by allowing sprinting while charging melee weapons, and by making said charge time shorter.  |
| Tier 1  | Tough Guy | ![](https://raw.githubusercontent.com/irbizzelus/random-noncode-stuff/refs/heads/main/Gilza_pics/Skill_Images/Fugitive/Tough_Guy.png)  | This skill now reduces camera shake and physical knockback from melee attacks to make melee playstyles more comfortable, while keeping other bonuses the same. |

\* - berserk visual screen flash preview: (Color, size, and how exactly it flashes, can be adjusted in Gilza mod options.)  
![](https://github.com/irbizzelus/random-noncode-stuff/blob/main/Gilza_pics/Skill_Images/Fugitive/Berserker_Visuals.gif?raw=true)

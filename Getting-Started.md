# Setup
Bepinex:
1. Download [BepInEx](https://github.com/BepInEx/BepInEx/releases/tag/v6.0.0-pre.1)
2. Follow any of the hundreds of guides online to install BepInEx
3. Download ```Nebula.dll``` from [the releases](https://github.com/CamOfFlage/Nebula/releases)
4. Drag and drop ```Nebula.dll``` into the ```Worldless/BepInEx/plugins``` folder

Project:
1. Create a new project
2. Add ```https://nuget.bepinex.dev/v3/index.json``` to your projects NugetSources
3. Add ```Bepinex 6.0.0-pre.1``` to your project
4. Add ```CamOfFlage.Nebula``` to your project, see a guide on installing Github packages [here](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-nuget-registry#installing-a-package)
5. Add all needed Worldless libraries from ```Worldless/BepInEx/interop``` to your project

Now your game and project is set up!

# Structuring your mod
Every mod needs a base Plugin class to be defined in the BepInEx loader.

``` C#
[BepInPlugin("com.YOUR_NAME.MOD_NAME", "MOD_NAME", "1.0.0")]
[BepInDependency("com.YOUR_NAME.Nebula")]
public class Plugin : BasePlugin
{
    public override void Load()
    {
        //Your load code here
    }
}
```
# Your first patch

Once you have defined your mod you will want to make a patch to change some element of the game. Let's start with a simple damage change:
``` C#
public class ExamplePatch : GlobalCombatTemplatePatch
{
    public override string PatchId => "ExamplePatch";
    public override string TemplateId => "Seraph";
    
    public override void Patch(CombatTemplate combatTemplate)
    {
        FighterManager seraphManager = new FighterManager(combatTemplate.enemy.fighter);
        AttackManager seraphAttack02 = seraphManager.OffensiveActions["seraph_attack02"].Attacks[0];
        Hit attack02Hit = seraphAttack02.HitClips[0].hit;
        attack02Hit.damage = 50;
    }
}
```
Let's break this down:

```PatchId => "ExamplePatch"``` defines your patch's id. This is used for indentification and debugging, so make it unique. This is used for all patch types.

```TemplateId => "Seraph"``` defines which enemy your patch is targeting.

```seraphManager.OffensiveActions["seraph_attack02"].Attacks[0]``` is getting the "seraph_attack02" OffensiveActionManager, and getting the first attack manager in it.

```seraphAttack02.HitClips[0].hit``` is getting the first HitClip of the attack, and getting it's hit

Then ```attack02Hit.damage = 50``` just sets the attack's damage absurdly high. (The starting max health is 8)

Then just register the patch in your plugin's load method:
``` C#
[BepInPlugin("com.YOUR_NAME.MOD_NAME", "MOD_NAME", "1.0.0")]
[BepInDependency("com.YOUR_NAME.Nebula")]
public class Plugin : BasePlugin
{
    public override void Load()
    {
        ExamplePatch examplePatch = new ExamplePatch();
        examplePatch.Register();
    }
}
```
Then you're all set! You can go test your mod.

Happy modding
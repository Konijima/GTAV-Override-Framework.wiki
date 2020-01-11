### Clone the repo:  
`git clone https://github.com/Konijima/GTAV-Override-Framework.git`  

***

You will need **ScriptHookVDotNet3.dll** as a dependency.  
Them simply add **GTAVOverride.dll** while your there.  
  
You can pick other mods to use in your mod.  
In this example we also use **OverridePersistence.dll**  
  
Usually, your mod extends from **GTA.Script** and you have to handle the same stuff all the time.  
By extending the class **GTAVOverride.ModBase**  your mod will receive event to control what happen   
to your mod when **ScriptHookVdotnet** is restarting for example. You can also bind to other mod.  
  
[View ModBase.cs](https://github.com/Konijima/GTAV-Override-Framework/blob/master/GTAVOverride/GTAVOverride/ModBase.cs)  
[View Boilerplate Example](https://github.com/Konijima/GTAV-Override-Framework/blob/master/OverrideBoilerplate/OverrideBoilerplate/Example.cs)    

***

### Boilerplate Example Class
```C#
using System;
using GTA.UI;
using GTAVOverride;
using OverridePersistence;

namespace OverrideBoilerplate
{
    public class Example : ModBase
    {
        public Example()
        {
            ModName = "Example Mod";
            OverrideMaxVersion = new Version("1.0.0.4");

            Started += Example_Started;
            Stopped += Example_Stopped;
        }

        protected override bool DependenciesValidator()
        {
            return (Persistence.Instance != null && Persistence.version <= new Version("1.0.0.4"));
        }

        protected override void Update()
        {
            Screen.ShowHelpTextThisFrame(ModName);
        }

        private void Example_Started(object sender, EventArgs e)
        {
             // hi glad your back
        }

        private void Example_Stopped(object sender, EventArgs e)
        {
             // oh noes its stopping quickly save everyone!
        }
    }
}
```

***
  
In this method we evaluate if the dependencies are **not null**, this way we know they have been loaded in the static realm, first.  
**DependenciesValidator()** must return true to **Init**, you can also compare version of any dependencies.  
You do not have to validate GTAVOverride [Override](https://github.com/Konijima/GTAV-Override-Framework/blob/master/GTAVOverride/GTAVOverride/Override.cs) because it is embed with [ModBase](https://github.com/Konijima/GTAV-Override-Framework/blob/master/GTAVOverride/GTAVOverride/ModBase.cs), it is always verified. 
  
```C#
protected override bool DependenciesValidator()
{
    return (Persistence.Instance != null && Persistence.version <= new Version("1.0.0.4"));
}
```

You can select the maximum version, since we never know what will change in the future.  
Technically, there is not much to update once we all contributed to make it optimized as much as possible.  
```C#
public Example()
{
    OverrideMaxVersion = new Version("1.0.0.4");
}
```
  
***
  
Page to be continued and extended if needed...
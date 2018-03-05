Ever wish you could change the rules you play the vanilla modules under?  This mod was inspired by LtHummus's original Unofficial KTaNE manual hack.

The Default seed for this mod is Seed #6502. (Manual included)

You can change this seed in the settings json.  In doing so, the game will generate the manual when you load up the next bomb.  The manauls will appear in the following directory, with a directory named for the seed you specified.
[table]
[tr][td]Platform[/td][td]Path[/td][/tr]
[tr][td]Windows[/td][td]%APPDATA%\..\LocalLow\Steel Crate Games\Keep Talking and Nobody Explodes\ModifiedVanillaManuals[/td][/tr]
[tr][td]Mac[/td][td]~/Library/Application Support/com.steelcrategames.keeptalkingandnobodyexplodes/ModifiedVanillaManuals[/td][/tr]
[tr][td]Linux[/td][td]~/.config/unity3d/Steel Crate Games/Keep Talking and Nobody Explodes/ModifiedVanillaManuals/[/td][/tr]
[/table]


[h1]For mod developers[/h1]
[u]Mod API[/u]
The mod exposes a public API that can be used by other mods to interoperate with it.
The API is exposed through a GameObject named [i]VanillaRuleModifierProperties[/i] that has an [i]IDicionary<string, object>[/i] component. This IDictionary contains keys and values (in this text also called properties) that allow for interoperation with the mod. The full set of keys is described in the table below.
If the GameObject does not exist it means that the Vanilla Rule Modifier mod is not installed.
Please note that the IDictionary is delcared with a generic value type of [i]object[/i] to allow each property to have their own types. The type of each property is detailed in the properties table. Make sure to cast the values to the right type and to pass objects of the right type when setting properties.
Available properties:
[table]
[tr][th]Key[/th][th]Type[/th][th]Can Set[/th][th]Description[/th][/tr]
[tr][td]RuleSeed[/td][td]int[/td][td]True[/td][td]Gets or Sets the rule seed.
Note: This property can only be written to during setup.[/td][/tr]
[tr][td]GetRuleManual[/td][td]string[/td][td]False[/td][td]Genenerates the manual for the currently set seed (If not already done) and returns the path to the directory containing that manual.[/td][/tr]
[tr][td]IsSeedVanilla[/td][td]bool[/td][td]False[/td][td]This is used to determine which rule set generator is in use.[/td][/tr]
[tr][td]IsSeedModded[/td][td]bool[/td][td]False[/td][td]Vanilla seed numbers are 1, 2, and everything -3 and below.[/td][/tr]
[/table]

API usage example:

    //Example method that uses the API to set the rule seed.
    public void SetRuleSeed(int seed, bool applyNextBomb)
    {
        GameObject vanillaRuleModifierAPIGameObject = GameObject.Find("VanillaRuleModifierProperties");
        if(vanillaRuleModifierAPIGameObject == null) //If the Vanilla Rule Modifer is not installed, return.
            return;
        IDictionary<string, object> vanillaRuleModifierAPI = vanillaRuleModifierAPIGameObject.GetComponent<IDictionary<string, object>>();
        if(applyNextBomb)
            vanillaRuleModifierAPI["RuleSeed"] = new object[] {seed, true};
        else
            vanillaRuleModifierAPI["RuleSeed"] = seed;
    }

A modded module that wishes to implement the rule generation should use the following abstracted class, and derive a class from it.  The mandatory functions to implement are void CreateRules() and string GetHTMLManual(out string filename).  The module then has to use the above API to get the seed, call InitializeRNG(seed), then CreateRules(). Generating the HTML manual, and writing it to the path is not required within the module itself, but should ideally be done as a courtesy.  Any other text based files and binary based files can be implemented within GetTextFiles and GetBinaryFiles. These are files that the HTML might refer to, like svg, javascript, images, css, fonts, etc...


    using System;
    using System.Linq;
    using System.Reflection;
    using Random = System.Random;
    
    namespace Assets.Scripts.RuleGenerator
    {
        public abstract class AbstractRuleGenerator
        {
            public bool Initialized { get; private set; }
            public bool RulesGenerated { get; protected set; }
            public int Seed { get; protected set; }
            public delegate int RandomNext(int min=0, int max=int.MaxValue);
            public delegate double RandomNextDouble();
            public delegate void RandomNextBytes(byte[] buf);
    
            public RandomNext Next { get; private set; }
            public RandomNext NextMax { get; private set; }
            public RandomNext NextMinMax { get; private set; }
            public RandomNextDouble NextDouble { get; private set; }
            public RandomNextBytes NextBytes { get; private set; }
    
            private object _random;
            private Type _rngType = typeof(Random);
            public void InitializeRNG(int seed, Type rngType=null)
            {
                Seed = seed;
                if (rngType != null)
                    _rngType = rngType;
    
                var nextMethod = _rngType.GetMethods(BindingFlags.Public | BindingFlags.Instance).FirstOrDefault(m => m.Name.Equals("Next") && m.GetParameters().Length == 0 && m.ReturnType == typeof(int));
                if (nextMethod == null) throw NotImplemented("int Next()");
    
                var nextmaxMethod = _rngType.GetMethods(BindingFlags.Public | BindingFlags.Instance).FirstOrDefault(m => m.Name.Equals("Next") && m.GetParameters().Length == 1 && m.GetParameters()[0].ParameterType == typeof(int) && m.ReturnType == typeof(int));
                if (nextmaxMethod == null) throw NotImplemented("int Next(int max)");
    
                var nextminmaxMethod = _rngType.GetMethods(BindingFlags.Public | BindingFlags.Instance).FirstOrDefault(m => m.Name.Equals("Next") && m.GetParameters().Length == 2 && m.GetParameters().All(x => x.ParameterType == typeof(int)) && m.ReturnType == typeof(int));
                if (nextminmaxMethod == null) throw NotImplemented("int Next(int min, int max)");
    
                var nextdoubleMethod = _rngType.GetMethods(BindingFlags.Public | BindingFlags.Instance).FirstOrDefault(m => m.Name.Equals("NextDouble") && m.GetParameters().Length == 0 && m.ReturnType == typeof(double));
                if (nextdoubleMethod == null) throw NotImplemented("double NextDouble()");
    
                var nextbytesMethod = _rngType.GetMethods(BindingFlags.Public | BindingFlags.Instance).FirstOrDefault(m => m.Name.Equals("NextBytes") && m.GetParameters().Length == 1 && m.GetParameters()[0].ParameterType == typeof(byte[]) && m.ReturnType == typeof(void));
                if (nextbytesMethod == null) throw NotImplemented("void NextBytes(byte[] buf)");
    
                object[] args = {seed};
                _random = Activator.CreateInstance(_rngType, args);
    
                Next = (min, max) => (int)nextMethod.Invoke(_random, new object[] { });
                NextMax = (min, max) => (int)nextmaxMethod.Invoke(_random, new object[] { min });
                NextMinMax = (min, max) => (int)nextminmaxMethod.Invoke(_random, new object[] { min, max });
                NextDouble = () => (double)nextdoubleMethod.Invoke(_random, new object[] {});
                NextBytes = bytes => nextdoubleMethod.Invoke(_random, new object[] { bytes });
                Initialized = true;
            }
    
            private NotImplementedException NotImplemented(string typeNotImplemented)
            {
                _rngType = typeof(Random);
                return new NotImplementedException(typeNotImplemented + " not implemented");
            }
    
            public abstract string GetHTMLManual(out string filename);
            public abstract void CreateRules();
    
            public virtual string[] GetTextFiles(out string[] textFilePaths)
            {
                textFilePaths = new string[0];
                return new string[0];
            }
    
            public virtual byte[][] GetBinaryFiles(out string[] binaryFilePaths)
            {
                binaryFilePaths = new string[0];
                return new byte[0][];
            }
        }
    }


Finally, if you wish for Twitch plays to link to the correct manual when vanilla rule modifier is in effect, then somewhere in the main module class, Declare 
    bool UsesVanillaRuleModifierAPI = true;
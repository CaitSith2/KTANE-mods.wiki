# For mod developers
**Mod API**
The mod exposes a public API that can be used by other mods to interoperate with it.
The API is exposed through a GameObject named _RuleSeedModifierProperties_ that has an _IDicionary<string, object>_ component. This IDictionary contains keys and values (in this text also called properties) that allow for interoperation with the mod. The full set of keys is described in the table below.
If the GameObject does not exist it means that the Vanilla Rule Modifier mod is not installed.
Please note that the IDictionary is delcared with a generic value type of _object_ to allow each property to have their own types. The type of each property is detailed in the properties table. Make sure to cast the values to the right type and to pass objects of the right type when setting properties.
Available properties:

| Key | Type | Can Set | Description |
| --- | --- | --- | --- |
| RuleSeed | int | True | Gets or Sets the rule seed. Note: This property can only be written to during setup. |
| GetRuleManual | string | False | Genenerates the manual for the currently set seed (If not already done) and returns the path to the directory containing that manual. |
| IsSeedVanilla | bool | False | This is used to determine which rule set generator is in use. |
| IsSeedModded | bool | False | Vanilla seed numbers are 1, 2, and everything -3 and below. |

API usage example:

    //Example method that uses the API to set the rule seed.
    public void SetRuleSeed(int seed, bool applyNextBomb)
    {
        GameObject ruleSeedModifierAPIGameObject = GameObject.Find("RuleSeedModifierProperties");
        if(ruleSeedModifierAPIGameObject == null) //If the Rule Seed Modifer is not installed, return.
            return;
        IDictionary<string, object> ruleSeedModifierAPI = ruleSeedModifierAPIGameObject.GetComponent<IDictionary<string, object>>();
        if(applyNextBomb)
            vanillaRuleModifierAPI["RuleSeed"] = new object[] {seed, true};
        else
            vanillaRuleModifierAPI["RuleSeed"] = seed;
    }

# External Mod Rule Seed Generation
A modded module that wishes to implement the rule generation should use the following abstracted class, and derive a class from it.  The mandatory functions to implement are void CreateRules(), string GetHTMLManual(out string filename) and string GetModuleType()

CreateRules() should create the full set of rules for whichever seed is specified.

GetHTMLManual() should return the Full HTML manual specific to the current seed.  Any static fonts/images/css/javascripts/etc... should be implemented into GetTextFiles() and GetBinaryFiles().

GetModuleType() should return the module type for that specific derived class.

The only other thing you have to do, is retrieve an instance of the derived class using GetInstance(<derived_class_type>), in order to retrieve the rules that currently apply.

    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Reflection;

    namespace Assets.Scripts.RuleGenerator
    {
        public abstract class AbstractRuleGenerator
        {
            public bool Initialized { get; private set; }
            public bool RulesGenerated { get; protected set; }
            public int Seed { get; protected set; }
            public delegate int RandomNext(int min = 0, int max = int.MaxValue);
            public delegate double RandomNextDouble();
            public delegate void RandomNextBytes(byte[] buf);

            public RandomNext Next { get; private set; }
            public RandomNext NextMax { get; private set; }
            public RandomNext NextMinMax { get; private set; }
            public RandomNextDouble NextDouble { get; private set; }
            public RandomNextBytes NextBytes { get; private set; }

            private object _random;
            private Type _rngType = typeof(Random);
            private static readonly Dictionary<Type, AbstractRuleGenerator> InstanceDictionary = new Dictionary<Type, AbstractRuleGenerator>();

            public static AbstractRuleGenerator GetInstance<T>() { return GetInstance(typeof(T)); }
            public static AbstractRuleGenerator GetInstance(Type T)
            {
                if (InstanceDictionary.ContainsKey(T))
                    return InstanceDictionary[T];

                AbstractRuleGenerator instance = Activator.CreateInstance(T) as AbstractRuleGenerator;
                if (instance == null) throw new NotSupportedException("Type not derived from AbstractRuleGenerator");
                instance.InitializeRNG(1);
                instance.CreateRules();
                instance.Seed = 1;
                return instance;
            }

            protected AbstractRuleGenerator()
            {
                InstanceDictionary[GetType()] = this;
            }

            public void InitializeRNG(int seed, Type rngType = null)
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

                object[] args = { seed };
                _random = Activator.CreateInstance(_rngType, args);

                Next = (min, max) => (int)nextMethod.Invoke(_random, new object[] { });
                NextMax = (min, max) => (int)nextmaxMethod.Invoke(_random, new object[] { min });
                NextMinMax = (min, max) => (int)nextminmaxMethod.Invoke(_random, new object[] { min, max });
                NextDouble = () => (double)nextdoubleMethod.Invoke(_random, new object[] { });
                NextBytes = bytes => nextdoubleMethod.Invoke(_random, new object[] { bytes });
                Initialized = true;
            }

            private NotImplementedException NotImplemented(string typeNotImplemented)
            {
                _rngType = typeof(Random);
                return new NotImplementedException(typeNotImplemented + " not implemented");
            }

            public abstract string GetModuleType();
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
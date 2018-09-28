# External Mod Rule Seed Generation

A modded module that wishes to implement rule generation should do the following:

## In the mod
* Add the `KMRuleSeedable` component (contained in ktanemodkit, but script also provided below) to the module prefab.
* Assign it to a field in the script (let's call it `RuleSeedable`).
* Use `RuleSeedable.GenRNG()` to obtain the random-number generator.
* Generate the rules from that.

## In the manual
* Include a reference to `js/ruleseed.js` (contained in the KtaneContent repo, and thus available on the website https://ktane.timwi.de, but script also provided below).
* Declare the functions `setRules(rnd)` and `setDefaultRules(rnd)`.
* Use the `rnd` variable to generate the same rules in the exact same way you did in the mod so that the two match up exactly.

Both random-number generators have a `ShuffleFisherYates` method that can be used to shuffle up a list or array.

# KMRuleSeedable.cs

This file is included here for completeness; it is contained in the ktanemodkit, so you already have a copy.

	using System;
	using System.Collections;
	using System.Collections.Generic;
	using System.Text.RegularExpressions;
	using UnityEngine;

	public class KMRuleSeedable : MonoBehaviour
	{
	    [SerializeField]
	    private int _seed = 1;

	    public MonoRandom GetRNG()
	    {
	        if (Application.isEditor)
	            return new MonoRandom(_seed);

	        GameObject ruleSeedModifierAPIGameObject = GameObject.Find("RuleSeedModifierProperties");
	        if (ruleSeedModifierAPIGameObject == null) // Rule Seed Modifer is not installed
	            return new MonoRandom(1);

	        IDictionary<string, object> ruleSeedModifierAPI = ruleSeedModifierAPIGameObject.GetComponent<IDictionary<string, object>>();
	        if (!ruleSeedModifierAPI.ContainsKey("RuleSeed"))
	            return new MonoRandom(1);

			//Add the module to the list of supported modules if possible.
		    if (ruleSeedModifierAPI.ContainsKey("AddSupportedModule"))
		    {
			    string key;
			    KMBombModule bombModule = GetComponent<KMBombModule>();
			    KMNeedyModule needyModule = GetComponent<KMNeedyModule>();

			    if (bombModule != null)
				    key = bombModule.ModuleType;
			    else if (needyModule != null)
				    key = needyModule.ModuleType;
			    else
				    key = Regex.Replace(gameObject.name, @"\(Clone\)$", "");

			    ruleSeedModifierAPI["AddSupportedModule"] = key;
		    }

	        return new MonoRandom((ruleSeedModifierAPI["RuleSeed"] as int?) ?? 1);
	    }
	}

	public class MonoRandom
	{
	    /// <summary>Initializes a new instance of the <see cref="T:System.Random" /> class, using a time-dependent default seed value.</summary>
	    /// <exception cref="T:System.OverflowException">The seed value derived from the system clock is <see cref="F:System.Int32.MinValue" />, which causes an overflow when its absolute value is calculated. </exception>
	    public MonoRandom() : this(Environment.TickCount)
	    {
	    }

	    /// <summary>Initializes a new instance of the <see cref="T:System.Random" /> class, using the specified seed value.</summary>
	    /// <param name="seed">A number used to calculate a starting value for the pseudo-random number sequence. If a negative number is specified, the absolute value of the number is used. </param>
	    /// <exception cref="T:System.OverflowException">
	    ///   <paramref name="seed" /> is <see cref="F:System.Int32.MinValue" />, which causes an overflow when its absolute value is calculated. </exception>
	    public MonoRandom(int seed)
	    {
	        Seed = seed;
	        var num = 161803398 - Math.Abs(seed);
	        _seedArray[55] = num;
	        var num2 = 1;
	        for (var i = 1; i < 55; i++)
	        {
	            var num3 = 21 * i % 55;
	            _seedArray[num3] = num2;
	            num2 = num - num2;
	            if (num2 < 0)
	            {
	                num2 += int.MaxValue;
	            }
	            num = _seedArray[num3];
	        }
	        for (var j = 1; j < 5; j++)
	        {
	            for (var k = 1; k < 56; k++)
	            {
	                _seedArray[k] -= _seedArray[1 + (k + 30) % 55];
	                if (_seedArray[k] < 0)
	                {
	                    _seedArray[k] += int.MaxValue;
	                }
	            }
	        }
	        _inext = 0;
	        _inextp = 31;
	    }

	    /// <summary>Returns a random number between 0.0 and 1.0.</summary>
	    /// <returns>A double-precision floating point number greater than or equal to 0.0, and less than 1.0.</returns>
	    protected virtual double Sample()
	    {
	        if (++_inext >= 56)
	        {
	            _inext = 1;
	        }
	        if (++_inextp >= 56)
	        {
	            _inextp = 1;
	        }
	        var num = _seedArray[_inext] - _seedArray[_inextp];
	        if (num < 0)
	        {
	            num += int.MaxValue;
	        }
	        _seedArray[_inext] = num;
	        return (double) num * 4.6566128752457969E-10;
	    }

	    public T ShuffleFisherYates<T>(T list) where T : IList
	    {
	        // Brings an array into random order using the Fisher-Yates shuffle.
	        // This is an inplace algorithm, i.e. the input array is modified.
	        var i = list.Count;
	        while (i > 1)
	        {
	            var index = Next(0, i);
	            i--;
	            var value = list[index];
	            list[index] = list[i];
	            list[i] = value;
	        }
	        return list;
	    }

	    /// <summary>Returns a nonnegative random number.</summary>
	    /// <returns>A 32-bit signed integer greater than or equal to zero and less than <see cref="F:System.Int32.MaxValue" />.</returns>
	    /// <filterpriority>1</filterpriority>
	    public virtual int Next()
	    {
	        return (int) (Sample() * 2147483647.0);
	    }

	    /// <summary>Returns a nonnegative random number less than the specified maximum.</summary>
	    /// <returns>A 32-bit signed integer greater than or equal to zero, and less than <paramref name="maxValue" />; that is, the range of return values ordinarily includes zero but not <paramref name="maxValue" />. However, if <paramref name="maxValue" /> equals zero, <paramref name="maxValue" /> is returned.</returns>
	    /// <param name="maxValue">The exclusive upper bound of the random number to be generated. <paramref name="maxValue" /> must be greater than or equal to zero. </param>
	    /// <exception cref="T:System.ArgumentOutOfRangeException">
	    ///   <paramref name="maxValue" /> is less than zero. </exception>
	    /// <filterpriority>1</filterpriority>
	    public virtual int Next(int maxValue)
	    {
	        if (maxValue < 0)
	        {
	            throw new ArgumentOutOfRangeException("maxValue");
	        }
	        return (int) (Sample() * (double) maxValue);
	    }

	    /// <summary>Returns a random number within a specified range.</summary>
	    /// <returns>A 32-bit signed integer greater than or equal to <paramref name="minValue" /> and less than <paramref name="maxValue" />; that is, the range of return values includes <paramref name="minValue" /> but not <paramref name="maxValue" />. If <paramref name="minValue" /> equals <paramref name="maxValue" />, <paramref name="minValue" /> is returned.</returns>
	    /// <param name="minValue">The inclusive lower bound of the random number returned. </param>
	    /// <param name="maxValue">The exclusive upper bound of the random number returned. <paramref name="maxValue" /> must be greater than or equal to <paramref name="minValue" />. </param>
	    /// <exception cref="T:System.ArgumentOutOfRangeException">
	    ///   <paramref name="minValue" /> is greater than <paramref name="maxValue" />. </exception>
	    /// <filterpriority>1</filterpriority>
	    public virtual int Next(int minValue, int maxValue)
	    {
	        if (minValue > maxValue)
	        {
	            throw new ArgumentOutOfRangeException("minValue");
	        }
	        var num = (uint) (maxValue - minValue);
	        if (num <= 1u)
	        {
	            return minValue;
	        }
	        return (int) ((ulong) ((uint) (Sample() * num)) + (ulong) ((long) minValue));
	    }

	    /// <summary>Fills the elements of a specified array of bytes with random numbers.</summary>
	    /// <param name="buffer">An array of bytes to contain random numbers. </param>
	    /// <exception cref="T:System.ArgumentNullException">
	    ///   <paramref name="buffer" /> is null. </exception>
	    /// <filterpriority>1</filterpriority>
	    public virtual void NextBytes(byte[] buffer)
	    {
	        if (buffer == null)
	        {
	            throw new ArgumentNullException("buffer");
	        }
	        for (var i = 0; i < buffer.Length; i++)
	        {
	            buffer[i] = (byte) (Sample() * 256.0);
	        }
	    }

	    /// <summary>Returns a random number between 0.0 and 1.0.</summary>
	    /// <returns>A double-precision floating point number greater than or equal to 0.0, and less than 1.0.</returns>
	    /// <filterpriority>1</filterpriority>
	    public virtual double NextDouble()
	    {
	        return Sample();
	    }

	    public int Seed { get; private set; }

	    private int _inext;
	    private int _inextp;
	    private readonly int[] _seedArray = new int[56];
	}

# js/ruleseed.js

This file is included here for completeness; it is contained in the KtaneContent repository, which the website https://ktane.timwi.de serves.

	class MonoRandom
	{
	    // Initializes a new instance of the class using the specified seed value.
	    constructor(seed)
	    {
	        this.seed = seed;
	        this._seedArray = new Array(56);
	        for (var i = 0; i < 56; i++)
	            this._seedArray[i] = 0;
	        var num = ((161803398 - (Math.abs(seed))) | 0);
	        this._seedArray[55] = num;
	        var num2 = 1;

	        for (var i = 1; i < 55; i = ((i + 1) | 0))
	        {
	            var num3 = ((Math.imul(21, i) % 55) | 0);
	            this._seedArray[num3] = num2;
	            num2 = ((num - num2) | 0);
	            if (num2 < 0)
	                num2 = ((num2 + 2147483647) | 0);
	            num = (this._seedArray[num3] | 0);
	        }

	        for (var j = 1; j < 5; j = ((j + 1) | 0))
	        {
	            for (var k = 1; k < 56; k = ((k + 1) | 0))
	            {
	                this._seedArray[k] = (((this._seedArray[k] | 0) - (this._seedArray[((1 + ((((k + 30) | 0) % 55) | 0)) | 0)] | 0)) | 0);
	                if ((this._seedArray[k] | 0) < 0)
	                    this._seedArray[k] = (((this._seedArray[k] | 0) + 2147483647) | 0);
	            }
	        }
	        this._inext = 0;
	        this._inextp = 31;
	    }

	    // Returns a random number between 0.0 and 1.0.
	    nextDouble(logging)
	    {
	        if (((++this._inext) | 0) >= (56 | 0))
	            this._inext = 1 | 0;
	        if (((++this._inextp) | 0) >= (56 | 0))
	            this._inextp = 1 | 0;
	        var num = ((this._seedArray[this._inext | 0] | 0) - (this._seedArray[this._inextp | 0] | 0)) | 0;
	        if ((num | 0) < 0)
	            num = ((num | 0) + 2147483647) | 0;
	        this._seedArray[this._inext | 0] = num | 0;
	        var result = +(num * 4.6566128752457969E-10);
	        if (logging)
	            console.log(`rnd.nextDouble() = ${result}`);
	        return result;
	    }

	    // Returns a non-negative random integer.
	    nextInt()
	    {
	        return ((+this.nextDouble() * 2147483647) | 0);
	    }

	    // Returns a non-negative random integer less than the specified maximum.
	    nextMax(maxValue)
	    {
	        return ((+this.nextDouble() * +maxValue) | 0);
	    }

	    // Returns a random integer within the specified range (minValue is inclusive, maxValue is exclusive).
	    next(minValue, maxValue, logging)
	    {
	        var result;
	        if (maxValue - minValue <= 1)
	            result = minValue;
	        else
	            result = this.nextMax(maxValue - minValue) + minValue;
	        if (logging)
	            console.log(`rnd.next(${minValue}, ${maxValue}) = ${result}`);
	        return result;
	    }

	    // Brings an array into random order.
	    // This method is equivalent to doing .OrderBy(x => rnd.NextDouble()) in C#.
	    // Returns a new array and leaves the original array unmodified.
	    shuffleArray(arr)
	    {
	        var sortArr = new Array(arr.length);
	        for (var i = 0; i < arr.length; i++)
	            sortArr[i] = { r: this.nextDouble(), v: arr[i] };
	        sortArr.sort((a, b) => a.r - b.r);
	        return sortArr.map(x => x.v);
	    }

	    // Brings an array into random order using the Fisher-Yates shuffle.
	    // This is an inplace array, i.e. the input array is modified.
	    shuffleFisherYates(list)
	    {
	        var i = list.length;
	        while (i > 1)
	        {
	            var index = this.next(0, i);
	            i--;
	            var value = list[index];
	            list[index] = list[i];
	            list[i] = value;
	        }
	        return list;
	    }
	}

	var presumedModuleName = null;

	function ruleseedInvokeSetRules()
	{
	    if (presumedModuleName === null)
	        presumedModuleName = document.getElementsByClassName('page-header-section-title')[0].innerText;

	    if (/^#(\d+)$/.exec(window.location.hash) && (RegExp.$1 | 0) !== 1)
	    {
	        var seed = RegExp.$1 | 0;
	        document.body.classList.add('ruleseed-active');
	        Array.from(document.getElementsByClassName('ruleseed-header')).forEach(x => { x.innerText = 'RULE SEED: ' + seed });
	        Array.from(document.getElementsByClassName('page-header-section-title')).forEach(x => { x.classList.add('ruleseed-seeded'); x.innerText = presumedModuleName + ' — rule seed: ' + seed; });
	        setRules(new MonoRandom(seed));
	    }
	    else
	    {
	        document.body.classList.remove('ruleseed-active');
	        Array.from(document.getElementsByClassName('page-header-section-title')).forEach(x => { x.classList.remove('ruleseed-seeded'); x.innerText = presumedModuleName; });
	        setDefaultRules(new MonoRandom(1));
	    }
	}

	document.addEventListener("DOMContentLoaded", function()
	{
	    Array.from(document.getElementsByClassName('section')).forEach(x =>
	    {
	        var div = document.createElement('div');
	        div.className = 'ruleseed-header';
	        x.insertBefore(div, x.firstChild);

	        div = document.createElement('div');
	        div.className = 'ruleseed-header';
	        x.insertBefore(div, null);
	    });
	    ruleseedInvokeSetRules();
	});

	window.onhashchange = ruleseedInvokeSetRules;

# For mod developers: Rule Seed Modifier’s API

The mod exposes a public API that can be used by other mods to interoperate with it.

The API is exposed through a GameObject named _RuleSeedModifierProperties_ that has an `IDicionary<string, object>` component. This dictionary contains keys and values (in this text also called _properties_) that allow for interoperation with the mod. The full set of keys is described in the table below.

If the GameObject does not exist, it means that the Rule Seed Modifier mod is not installed.

Please note that the dictionary is declared with a generic value type of _object_ to allow each property to have their own types. The type of each property is detailed in the following table. When setting properties, make sure to set them to values of the correct type. When retrieving properties, cast the values to the right type.

**Available properties:**

| Key | Type | Can Set | Description |
| --- | --- | --- | --- |
| RuleSeed | int | True | Gets or sets the rule seed. Note: This property can only be written to during setup. |
| GetRuleManual | string | False | Genenerates the manual for the currently set seed (if not already done) and returns the path to the directory containing that manual. |
| IsSeedVanilla | bool | False | (legacy) Gets a value indicating whether the rule seed is equal to 1. |
| IsSeedModded | bool | False | (legacy) Gets a value indicating whether the rule seed is not equal to 1. |

API usage example:

    //Example method that uses the API to set the rule seed.
    public void SetRuleSeed(int seed, bool applyNextBomb)
    {
        GameObject ruleSeedModifierAPIGameObject = GameObject.Find("RuleSeedModifierProperties");
        if (ruleSeedModifierAPIGameObject == null) //If the Rule Seed Modifer is not installed, return.
            return;
        IDictionary<string, object> ruleSeedModifierAPI = ruleSeedModifierAPIGameObject.GetComponent<IDictionary<string, object>>();
        if (applyNextBomb)
            vanillaRuleModifierAPI["RuleSeed"] = new object[] { seed, true };
        else
            vanillaRuleModifierAPI["RuleSeed"] = seed;
    }

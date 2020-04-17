# Pluggable effect design

All effects inherit from the `effect` class (defined in [`Software/effects/effect.h`](https://github.com/afms135/signl/blob/7d9dcf9bfa15112adc256c8d4a3c88046726b70a/Software/effects/effect.h)) and are *required* to implement
the following API:

```C++
#include "effect.h" //Defines base effect class

class plugin : public effect
{
public:
	plugin(unsigned int rate);       //Initilise the plugin and any private members, sample rate given in rate.
	float process(float in);         //Process one sample of audio (Called in a separate thread!).
	void paramset(param p, float v); //Set the parameter p to the value v.
	std::string name();              //Return a string containing the plugin name.
	std::string paramname(param p);  //Return a string containing a description of the parameter p.
	float paramval(param p);         //Return the current value of parameter p.
	gui_icon icon();                 //Return a icon index representing this plugin.
private:
	//Any internal data/helper functions
};

PLUGIN_API //Allows class to be loaded as a plugin
```

If the effect is being compiled as a plugin the class *must* be called `plugin` and the macro `PLUGIN_API` be defined at the end of the `cpp` file.

Effects have four configurable parameters: `PARAM_A`, `PARAM_B`, `PARAM_C` and `PARAM_D`. Parameters are defined to be
single precision floating point numbers between `0.0` and `1.0`.

Effects can use any of the icons defined [here](https://github.com/afms135/signl/blob/7d9dcf9bfa15112adc256c8d4a3c88046726b70a/Software/effects/effect.h#L84) in the `icon()` function.

# How to make a new effect plugin.

The easiest way to start a new plugin is to copy an existing one and modify it (the amplifier plugin is the easiest to start with):

`cd Software/effects`

`cp amp.cpp myeffect.cpp`

Then modify `myeffect.cpp` to your leisure.

Then to build and test the new plugin run `make` from the `Software` or `effects` directory (The `Makefile` in the effects directory will build any `cpp` file within this folder), then restart the `signl` software and it should load the new plugin on startup.

# Advanced usage 

If an effect requires more than one `cpp` file the `Makefile` needs to be modified to add a custom build rule for
that plugin.

An example of this is the reverb plugin which depends on `cpp` files in the FFTConvolver directory.

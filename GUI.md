The [User Guide](https://github.com/afms135/signl/wiki/User-Guide) covers the features of the GUI. The [Doxygen documentation](https://afms135.github.io/signl/classgui.html) provides details of the GUI class.

# Design

The GUI was designed to provide user interaction with the unit. The main aims were for it to be as easily understood as possible, while providing access to all the features of the project.

Visually, the design mimicked retro electronics, such as a GameBoy. Each effect was given its own sprite, and the font was chosen as it was reminiscent of this era of electronics. 

The visuals update in response to changes from the user via the joystick and control knobs.

# Software

The GUI class inherits from the LCD class, and provides member functions to draw sprites, font, and rectangles on the LCD's frame buffer. It provides three public member functions to show different information of the audio effect chain. 

The first public member function is the _signl\_view_. This displays a sprite for each effect currently in the signal chain on the top half of the screen.

The second public member function is the _param\_view_, which is used to show the name of the current effect, and the name and value of its variable parameters. It also shows an arrow beneath the signal chain to indicate which parameter is currently selected.

the third public member function is the _level\_view_, which shows the peak volume level bars for each position in the effect chain over the last #BUFFER_LENGTH number of samples.

There are two display states, which are toggled by pressing in on the joystick. In both states, the _signl\_view_ is shown, and the _param\_view_ and _level\_view_ are toggled between the two states.

# Photos

The top row shows photos of the display in _param\_view_. The bottom row shows _level\_view_.

![GUI Photos](https://github.com/afms135/signl/blob/master/Media/gui_photos.jpg)
The [User Guide](https://github.com/afms135/signl/wiki/User-Guide) covers the features of the GUI. The [Doxygen documentation](https://afms135.github.io/signl/classgui.html) provides details of the GUI class.

The GUI class inherits from the LCD class, and provides member functions to draw sprites, font, and rectangles on the LCD's frame buffer. It provides three public member functions to show different information of the audio effect chain. 

The first public member function is the _signl\_view_. This displays a sprite for each effect currently in the signal chain on the top half of the screen.

The second public member function is the _param\_view_, which is used to show the name of the current effect, and the name and value of its variable parameters. It also shows an arrow beneath the signal chain to indicate which parameter is currently selected.

the third public member function is the _level\_view_, which shows the peak volume level bars for each position in the effect chain over the last #BUFFER_LENGTH number of samples.

There are two display states, which are toggled by pressing in on the joystick. In both states, the _signl\_view_ is shown, and the _param\_view_ and _level\_view_ are toggled between the two states.
The [User Guide](https://github.com/afms135/signl/wiki/User-Guide) covers the features of the GUI. The [Doxygen documentation](https://afms135.github.io/signl/classgui.html) provides details of the GUI class.

# Design

The GUI was designed to provide user interaction with the unit. The main aims were for it to be as easily understood as possible, while providing access to all the features of the project.

Visually, the design mimicked retro electronics, such as a GameBoy. Each effect was given its own sprite, and the font was chosen as it was reminiscent of this era of electronics. 

The visuals update in response to changes from the user via the joystick and control knobs.

# Software

The GUI class inherits from the LCD class, and provides member functions to draw sprites, font, and rectangles on the LCD's frame buffer. 

## Private Members

The _putsprite_ function uses the LCD's _putpixel_ function to display a predefined image on the screen. The image is stored in a [_Sprite_](https://github.com/afms135/signl/blob/master/Software/assets/assets.h) object, which stores the pixel art of the image, and the image width. The _putsprite_ function uses this width, to update the LCD's frame buffer line-by-line. 

The _putchar_ function takes a char argument, and uses a list of [predefined Sprite objects for each letter](https://github.com/afms135/signl/blob/master/Software/assets/font.cpp) to call the _putsprite_ function.

The _putstring_ function uses the _putchar_ function to write a string to the display, keeping track of a cursor and updating it when a char is written, a space is needed, or a newline character is found. This aligned all chars in the string on the display

The _putrect_ function prints a rectangle on the display, but uses the LCD's _invpixel_ function, which allows the rectangle to be "overlayed" over an existing sprite (or char), so that both the art and the rectangle can still be seen.

## Public Members

The GUI class provides four public member functions to show different information of the audio effect chain. These functions use the private members to build up full display screens.

The first public member function is the _signl\_view_. This displays a sprite for each effect currently in the signal chain on the top half of the screen.

The second public member function is the _param\_view_, which is used to show the name of the current effect, and the name and value of its variable parameters. It also shows an arrow beneath the signal chain to indicate which parameter is currently selected.

The third public member function is the _level\_view_, which shows the peak volume level bars for each position in the effect chain over the last #BUFFER_LENGTH number of samples.

The fourth public member function is the _tuner\_view_, which shows the equal temperment note closest to the current input signal, and an indicator of how sharp or flat the input is in comparison to that note.

There are three display states, which are toggled by pressing in on the joystick. In both states, the _signl\_view_ is shown, and the _param\_view_, _level\_view_ and _tuner\_view_ are toggled between the three states.

# Photos

The top row shows photos of the display in _param\_view_. The bottom row shows _level\_view_.

![GUI Photos](https://github.com/afms135/signl/blob/master/Media/gui_photos.jpg)

It has proven slightly difficult to achieve high quality photos of the screen because it is quite reflective.

[The next page in the wiki](https://github.com/afms135/signl/wiki/Tuner) discusses the _tuner\_view_.
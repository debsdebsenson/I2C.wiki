# Image to communicate (I2C)

## App development in Python
The App is supposed to use Pygaze.org or Pypi.org libraries to track the movement of the eyes of the user. These libraries are sophisticated enough to track the movement reliably as of now. The goal is to produce a shippable app, which runs on most devices such as iOS, Android, Linux and Windows.

This packaging is thought to happen with the help of Kivy.org.

### UI
The User Interface can be split in 2 main sections. 1. the building of a 'Session', which allows the user to select up to 16 (?) images from a data base and arrange them on the screen.
#### Building the 'Session'
* These collections can then be saved and stored locally for reusing purposes.
* Images can be grouped together for easier access (i.e. Basic neccessities, food items, body parts etc.)

#### Using the 'Session'
* The User is prompted to have a look at the images for some seconds (10?) to decide which one is most accurately describing their needs.
* After that time is up, the user looks at one side of the screen for x seconds.
* Quick ideas for features: The selected side is framed in colour to allow real time adjustment of gaze. Potential addition: Blinking to select the side quicker.
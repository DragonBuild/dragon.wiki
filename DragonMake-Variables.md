|  Name  | Possible Values | Description  | 
|---|---|---|
|  TWEAK_NAME  |  * | Name of the tweak. Should match your tweak's plist name |
| TWEAK_TYPE |  Tweak, Prefs, SubTweak, Library  | The type of file to build. SubTweak is a tweak to be packaged with the tweak in its superdirectory |
| LOGOS_FILE |  *.x/*.xm  | A file that $THEOS/logos.pl should preprocess. If you have an .xm file put it here |
|  TWEAK_FILES  |  *.m/*.mm |  Files to be compiled with your tweak. Anything compilable goes here. Bash syntax is supported |
|  INSTALL_CMD  |  * |  What should be executed over ssh after installing the package |
| LIBS | * | Libraries to link. objc and objc++ are automatically included. |
| FRAMEWORKS | * | Frameworks to compile against. CoreFoundation, Foundation, UIKit, CoreGraphics, and QuartzCore are included by default, along with Preferences, if TWEAK_TYPE is "Prefs" |
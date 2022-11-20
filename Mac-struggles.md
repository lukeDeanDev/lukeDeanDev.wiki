In October 2021, after 30-40 years of working with computers, I started working with a MacBook at my new job.  About nine months later, I'd purchased one for myself.  They're very high quality machines, and they're great for productivity.

I still struggle with a number of things, especially when I deviate from "The Apple Way."  I'll try to keep an updated list of these things here for myself.

## General

The information here will prove to be very useful:  https://www.stuartellis.name/articles/mac-setup/

## Home and End keys
Make the Home and End keys do what they're supposed to do.. if you have Home and End keys...

Create ~/Library/KeyBindings/DefaultKeyBinding.dict as
```
{
/* Remap Home / End keys */
/* Home Button*/
"\UF729" = "moveToBeginningOfLine:"; 
/* End Button */
"\UF72B" = "moveToEndOfLine:"; 
/* Shift + Home Button */
"$\UF729" = "moveToBeginningOfLineAndModifySelection:"; 
/* Shift + End Button */
"$\UF72B" = "moveToEndOfLineAndModifySelection:"; 
/* Ctrl + Home Button */
"^\UF729" = "moveToBeginningOfDocument:"; 
/* Ctrl + End Button */
"^\UF72B" = "moveToEndOfDocument:"; 
/* Shift + Ctrl + Home Button */
"$^\UF729" = "moveToBeginningOfDocumentAndModifySelection:";
/* Shift + Ctrl + End Button*/
"$^\UF72B" = "moveToEndOfDocumentAndModifySelection:"; 
}
```

## Mouse

The multiple "Scrolling Speed" settings are important if you're using a mechanical scrollwheel.  Apple's "Magic Mouse" with its imaginary scrollwheel seems to automatically do the right thing without requiring the extra configuration.

System Preferences -> Mouse
* Natural scrolling: uncheck this (We want to scroll down the page when we roll the scrollwheel down.)
* Tracking Speed: all the way up
* Scrolling Speed: about midway

System Preferences -> Accessibility -> Pointer Control -> Mouse Options button
* Scrolling Speed: all the way down.  This is actually the scrollwheel acceleration, which we do not want

## Running things

`open` is like `start`.  `-n` is "new", `-a` is the app name, `--args`...

You can create an ".app" with the "Script Editor" app.  A simple "AppleScript" for opening Chrome in incognito mode would be
```
do shell script "open -na 'Google Chrome' --args --incognito"
```
And save it in the "Application" format.  You can assign an icon to that and drag it onto the dock.
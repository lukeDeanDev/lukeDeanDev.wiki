In October 2021, after 30-40 years of working with computers, I started working with a MacBook at my new job.  About nine months later, I'd purchased one for myself.  They're very high quality machines, and they're great for productivity.  Three years later, MacBooks are all I use.

I still struggle with a number of things, especially when I'm not using Apple hardware.  I'll try to keep an updated list of these things here for myself.

## General

Always start with this:  https://www.stuartellis.name/articles/mac-setup/

There are a number of interesting rabbit holes to go down there.

## Home and End keys

I still use mainstream keyboards, via a docking station.  Here's how to make Home and End keys do what they're supposed to do.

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

I like corded optical mice, especially when working with a docking station.  They don't require charging.  They can't get lost.  They're inexpensive.  They're trouble-free.  There's no Bluetooth pairing or radio interference to deal with.  However, Apple's support for standard mice gets worse with each new version of MacOS, so I've mostly abandoned these in frustration.

I use Apple's "Magic Mouse" most of the time now.  It's expensive and it occasionally requires charging, but most of the time it works like a dream.

I originally wrote these notes for standard mice, but some of them apply to the Magic Mouse too.

System Preferences -> Mouse
* Natural scrolling: uncheck this (The scrollwheel should move the scrollbar, not the content.)
* Tracking Speed: all the way up
* Scrolling Speed: about midway (Magic Mouse doesn't have this setting.)

System Preferences -> Accessibility -> Pointer Control -> Mouse Options button
* Scrolling Speed: This is actually scrollwheel acceleration.  For the Magic Mouse, since it has no physical scrollwheel, about halfway up is nice.  Turn this all the way down when using a physical scrollwheel.

## Running things

`open` is like `start`.  `-n` is "new", `-a` is the app name, `--args`...

You can create an ".app" with the "Script Editor" app.  A simple "AppleScript" for opening Chrome in incognito mode would be
```
do shell script "open -na 'Google Chrome' --args --incognito"
```
And save it in the "Application" format.  You can assign an icon to that and drag it onto the dock.
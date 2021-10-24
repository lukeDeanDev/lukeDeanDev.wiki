After 30-40 years of working with computers, I started working with a MacBook.  These are some tips that make it less painful for me.

## General

The information here will prove to be very useful:  https://www.stuartellis.name/articles/mac-setup/

## Home and End keys
Make the Home and End keys do what they're supposed to do.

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

System Preferences -> Mouse
* Scroll Direction (Natural): uncheck this
* Tracking Speed: all the way up
* Scrolling Speed: about midway

System Preferences -> Accessibility -> Pointer Control -> Mouse Options button
* Scrolling Speed: all the way down.  This is actually the scrollwheel acceleration, which we do not want



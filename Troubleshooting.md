Here are some common problems and possible solutions:
##### #VALUE! message when encrypting text.
You may have entered an invalid key. Make sure your key contains no equal signs ( = ), apostrophes ( ‘ ), quotation marks ( “ ” ), or any non-standard keyboard characters.
##### Gibberish or #VALUE! message when decrypting text.
You likely entered the incorrect key. The key must exactly match the key used to encrypt it. Remember that keys are case-sensitive and cannot have any trailing spaces.

Also always make sure when copying and pasting text that you paste values only. This may involve a special shortcut or menu selection.
##### Tea.lock runs slow on my device.
The process of encrypting and decrypting can take some time, depending on the speed of your device, browser, and internet connection.

One small fix is to make sure that the key generator is not activated when you’re not using it. When it’s active, a new key will be generated every time a change is made to the sheet. To speed up Tea.lock, change the generator’s on/off cell from `1` to a `0`.

The debug table will have a similar effect if it is active, so make sure it is deactivated when you don’t need it.
##### I have followed the user guide exactly and I am still getting a bad result.
It is possible your copy of Tea.lock is broken; a single cell accidentally modified only slightly can result in huge malfunctions. Try producing a new copy of Tea.lock from the source file, found here.

If that does not solve your problem, you may contact development by emailing tea.lock@protonmail.com.
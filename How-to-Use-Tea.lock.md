Read below to learn how to use Tea.lock.

# sheet overview
When you open Tea.lock, you will see it consists of three separate sheets: teacup, kettle, and dev.

The first sheet, teacup, is the only one you need in order to use Tea.lock for its regular purpose. The others are only relevant to you if you are interested in studying or modifying Tea.lock. Click the tabs to view each sheet.

Here’s a brief explanation of each sheet:
### teacup
This is the complete user interface of Tea.lock. Here you will make and enter keys, enter plaintext to be encrypted, and enter ciphertext to be decrypted. To the right of the main cells is the debug cells, which become visible if you change the `0` to `1`.
### kettle
The kettle is what makes Tea.lock steep. All of Tea.lock’s programming for processing keys, encrypting plaintext, and decrypting ciphertext are contained in the kettle.

You will notice the kettle systems are color-coded. This makes reference for modding easier, and there are notes and labels to help you understand different cells, columns, and rows’ functions.
Avoid unintentionally opening and editing this sheet, as changes can cause Tea.lock to lose its functionality.
### dev
This sheet contains a development log that's no longer used.

# using Tea.lock
To begin using Tea.lock, download or make a copy of the source file ([found here](https://github.com/jdg2011/Tea.lock/releases)). You can choose between the .gsheet, .xlsx, and .ods editions. Each is slightly modified to accommodate the requirements of Google Sheets, Microsoft Excel, and LibreOffice Calc respectively.
To use the Google Sheets edition, open it and select from the top menu “File > Make a copy.” To use the .xlsx or .ods versions, download it and open it with the appropriate program.

### key entry
Before you can encrypt or decrypt anything in Tea.lock you must have a valid key in the key entry.

To enter a key, highlight cell A4 and type in your key.

Alternatively, you may paste it in, but make sure you paste values only, without formatting. Pasting with formatting may break your copy of Tea.lock.

If you do not already have a key you want to use, you can get one by activating the random key generator. You can activate it by entering `1` without quotes into cell A6.

Once a key has been generated, copy it and paste it into the key entry (again, values only).

You may create your own key if you wish, although it is not recommended. Randomly generated keys are the most secure and guaranteed to work.

If you do create a key, you must ensure the following: that it is exactly 20 characters long, that it contains only standard keyboard characters, and that it does not contain a space, an equal sign, an apostrophe, or quotation marks.

Any keys not conforming to these guidelines will result in error messages or malfunctions.

Whatever key you use, make sure your write it down somewhere safe so that you can access information you encrypt with it later. Keep in mind that keys are case-sensitive.

### encrypting text
With a valid key in place, encrypting text is simple: highlight cell A9, type in the text you wish to encrypt, and hit enter. If you are pasting text in, make sure you use paste values only.

Note that Tea.lock can only encrypt up to 100 characters at a time. The character counter will warn you if you go over 100. If you ignore the counter, anything typed beyond the 100-character limit will be lost in the final output.

After Tea.lock has processed the plaintext, the ciphertext will appear in cell B9. Highlight the grey cell and copy the ciphertext to store wherever and however you like. You may want to attempt decrypting to ensure your copy of Tea.lock is functioning correctly.

### decrypting text
In order to successfully decrypt any ciphertext, Tea.lock must have the same key entered that was used to encrypt it.

With the correct key in place, paste your ciphertext into cell A11. Again, make sure you paste values only. After Tea.lock has finished processing, the hidden plaintext will appear in cell B11.

Congratulations! You have successfully decrypted ciphertext with Tea.lock.

### debug
When activated, the debug table gathers information from the kettle and compiles it so you can monitor how Tea.lock reacts to various input. It is especially useful in testing and refining key hashes, if you are modifying your copy of Tea.lock.

#### **Author's Note**
This looks complicated, but it's really not. Trust me.

#### **Creating your modified shaderpack**

1. Install the shaderpack you would like to your shaderpacks folder (Most likely %appdata%\.minecraft\shaderpacks on Windows), and make sure that it works. **Remember to keep the download of the original shaderpack in a text file somewhere!**

2. Extract the entire contents of the original shaderpack into another folder inside your shaderpacks directory (Remember to keep the old one!)

3. Edit what you would like and test the changes in-game.

7. Test your modified shaderpack

8. Congrats! You're now able to move on to the next section!

#### **Setting up the Header file**
The header file stores basic information about where the original shaderpack comes from, your name, and more.
Here's how to create one:

1. Open your modified shaderpack folder. You should be looking at a folder named "shaders" but not inside it.

2. Create a file called "header.txt" and open it in your favorite editing program. (Notepad++ recommended).

3. Look at the example down below and change the data to your liking.

4. Save the file.

[Pastebin Version](http://pastebin.com/i6zQKD3T)

`original-file-name: seus-v10.1-Preview2.zip`

`original-download-link: http://sonicether.com/shaders/download/v10.1Preview2/`

`modified-owner: ArrayPro`

`modified-version: 1.0.0`

`modified-name: Weather and Nvidia Patch`

***


#### **Setting up the patch application**
Having trouble with this section? Watch [this GIF](http://gfycat.com/DirtyMinorGrebe).

1. Create a folder, preferrably on your desktop, to store all of the needed files.

2. Create a folder inside of the one just made, and name it "modified" _(doesn't matter)_.

3. Copy the "shaders" folder and the "header.txt" file you just made into the folder.

4. Select both of them and right click. From there, send it to a .zip folder. [(Windows Screenshot)](http://puu.sh/h4kXv/216e7c98e8.png)

5. Name the newly-created .zip file "modified.zip"

6. Drag the original shaderpack- _without ANY modifications-_ to the folder on your desktop. Do not rename or extract it.

7. Great! Now you're ready to run the program.

#### **Running the patch application**

You're really close! Now, we just have to run the application and get the file!

1. Download the newest version of ShadersPatcher.jar and put it inside the folder with the two zip files.

2. Open a Command Prompt/Terminal pointing to the folder. There are numerous ways to do this. Open CMD/Terminal and "cd" to the directory, shift-right click (Windows Only) and choose "Open Command Prompt Here", or on Windows 8 using the blue menu. Whatever way you're using, get to that directory (the folder on your desktop).

3. Now, we have to run the .jar file and tell it to _compile_ it into a patch file. Thankfully, this is really easy. Just type `java -jar ShadersPatcher.jar create` and wait until you see "Done!" (or the window closes).

4. You're done! You'll notice a new "data" folder was created. Open that, and then open the folder named "new". Inside there, you will see a file called "distribute.txt". Congratulations, you have your patch file! Feel free to rename it to whatever you want, just remember to keep the .txt extension, and don't open the file and mess with it.
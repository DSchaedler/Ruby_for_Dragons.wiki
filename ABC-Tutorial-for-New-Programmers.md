_By Dee Schaedler_

This tutorial assumes that you have never programmed before. If you have programming experience, the [Ruby on Wings tutorial](https://github.com/DSchaedler/Ruby_for_Dragons/wiki/Ruby-on-Wings) will provide an overview of the Ruby language for use with DragonRuby.

This tutorial does not assume that you are dumb, or don't know how to use computers. It uses adult language, and ways of explaining things. However, most people who want to start programming have never used the more difficult parts of their computer, and this tutorial tries to compensate for that. 

# Step 0 - Install the Engine
You've come across DragonRuby somehow, and you have a desire to make a game. DragonRuby is a great choice for making games! It is lightweight, easy to iterate ideas in, and has an affectionate community.

The first thing we'll have to do is get a copy of the game engine. You may have already received one through a game jam or bundle. If you haven't, head on over to [DragonRuby's Itch.io page](https://dragonruby.itch.io/dragonruby-gtk) to purchase a standard license. The game toolkit is available on Windows, macOS, Linux and Raspberry Pi. This tutorial will assume that you are making a game on Windows.

Once you've purchased a license for the engine, you should receive an email with a download link. Download the `dragonruby-gtk-windows-amd64.zip` file, or the correct file for your computer. If you need to download it again later, you can also find download links in your Itch.io library.

After downloading the file it will be in your `Downloads` folder, or wherever you saved it. It's fine to leave it there for now. Double click the `.zip` file to open it, then click `Extract All` at the top of the screen. If the option isn't there, click "Compressed Folder Tools" first. Leave the default options in place, and click `Extract`. Your computer will do some work, then open a folder containing a file `.itch.toml` and a folder `dragonruby-windows-amd64`. Whenever we reference the "DragonRuby Folder" going forward, this is the folder we mean. I'll attempt to reference it by it's full name, but I may occasionally call it just the "DragonRuby Folder".

Open the folder `dragonruby-windows-amd64`. This is where the game engine lives. If you double click `dragonruby.exe`, the engine will start and you will be greeted with a welcome screen. If you receive a screen that "Windows protected your PC", you can click `More info` and then `Run anyway`. If you get a "Windows Security Alert", click both checkboxes on the screen, and then press `Allow Access`.

The welcome screen will encourage you to read the official docs, which can be found by opening the `docs` folder, then double clicking `docs.html`. This will open a website with the "manual" for DragonRuby.

The welcome screen will also encourage you to join the [Official DragonRuby Discord](http://discord.dragonruby.org/). This is highly recommended, as it is a great resource to ask questions, share your work, and meet other people using DragonRuby (people who use DragonRuby call themselves "Dragonriders"). No question is too small to ask in the community discord.

The last thing we need to do before moving on to Step 1 is open the code. Unlike other game engines or game toolkits, DragonRuby does not come with any built-in editors. You have to edit the files directly, and then the engine will read them and run the code inside.

Leaving the engine window open, open the `dragonruby-windows-amd64` folder. Open the `mygame` folder, and then the `app` folder. This folder contains three files; `main.rb`, `repl.rb`, and `tests.rb`. Focus on `main.rb` for now, and ignore the other two files.

Either right click the `main.rb` file and choose `Edit` from the menu, or choose `Open with`, then `Choose another app`, then `More apps` then `Notepad`. Also select the checkbox to make `Notepad` the default app, then click `OK`.

A window will open with some text in it. This is the code that determines what shows on the engine screen! It will be helpful to "snap" the windows side by side, with the code on one side, and the engine window on the other.

You're now ready to write some code!

# Step 1 - Understanding the Sample Code

Let's take a minute to review what's in Notepad on our screen. This is what the code should look like:

```
def tick args
  args.outputs.labels  << [640, 500, 'Hello World!', 5, 1]
  args.outputs.labels  << [640, 460, 'Go to docs/docs.html and read it!', 5, 1]
  args.outputs.labels  << [640, 420, 'Join the Discord! http://discord.dragonruby.org', 5, 1]
  args.outputs.sprites << [576, 280, 128, 101, 'dragonruby.png']
end
```

Let's walk through this line by line.

`def tick args`  
A tick is the most basic unit of time in a video game. In DragonRuby, a Tick is the same thing as a Frame in games and other engines. All of the code that you write will happen within a single tick, and and visual changes you make will happen at the end of the tick. In DragonRuby, you are limited to 60 ticks per second.

This line of code is just telling the game engine where to start the tick. `def` means that we're starting a block or section of code. `tick` is the name of that section. `args` is a parameter what we use to interact with the game engine.

`args.outputs.labels << [640, 500, 'Hello World!', 5, 1]`  
This line of code is making the first line of text appear on the screen; `Hello World!`. This is a common first program to create in programming languages, and we'll unpack each part of this line later.

`args.outputs.labels  << [640, 460, 'Go to docs/docs.html and read it!', 5, 1]`  
This line of code makes the second line of text appear, the one instructing the programmer to read the manual.

`args.outputs.labels  << [640, 420, 'Join the Discord! http://discord.dragonruby.org', 5, 1]`  
This line of code makes the third line of text appear, the one directing the programmer to join the DragonRuby Discord server.

`args.outputs.sprites << [576, 280, 128, 101, 'dragonruby.png']`  
This line of code loads the image file for the DragonRuby logo that is shown under the text.

`end`  
This line of code ends the section or block that we started with `def tick args`. It tells the game engine that tick is done, and it can move on to the next step, in this case, running tick again.

Altogether, this code creates the screen that shows when you launch `dragonruby.exe`. You can see that each line of text on the screen has a corresponding line in the code, and the logo does as well. This code, contained in the `tick` block, is actually running 60 times per second. 60 times per second, DragonRuby is clearing the screen, and drawing each of these elements back onto it. Because none of the elements are changing though, it looks like nothing is moving at all.

***

To Review:
- We learned that all of the code in DragonRuby runs inside of a block named `tick`.
- We start this block with `def tick args` and end it with `end`.
- We can make text and images appear on the screen, using code that we'll explore later.
- Anything that is on the screen gets cleared, and then replaced 60 times each second, whenever `tick` starts again from the top.

# Step 2 - Hello World
We're finally going to edit the text that's in the notepad window. Go ahead and remove everything that's there. Just trust me, we're going to put stuff back. Typing everything out the long way, instead of copying and pasting. It will give you much needed practice and understanding.

Lets start with a basic template. Once your notepad screen is empty, type this in.

```
def tick args
end
```

If you hit save now and check the DragonRuby screen, you'll see that all of the text and the image has disappeared. That's because we took out all of the lines telling DragonRuby to put stuff on the screen. Remember that everything on the screen gets cleared when `tick` starts, and then stuff is added when `tick` ends. If there's no code telling DragonRuby what to draw, then it won't draw anything.

DragonRuby will try to automatically load any changes you save to the `main.rb` file, which lets us make and see improvements in real time. 

Lets add some more code to what we have already.
```
def tick args
  args.outputs.labels << [640, 360, 'Hello World']
end
```

Be careful to put 2 spaces before the line we're adding. This is what tells DragonRuby that this code should be part of the `tick` block, and it should run inside of `tick`.

If you save the notepad file now, you should see the text "Hello World" appear on the DragonRuby screen, near the center. Let's break down each part of the line we added.

`args`  
This is a keyword we use to interact with DragonRuby. It basically tells the game engine, "Hey, listen to me! I need you to do something!".

`outputs`  
This keyword tells the game engine that we want it to make something happen, usually, put something on the screen. Our command is now "Hey! I need you to put something on the screen!"

`labels`  
This keyword tells DragonRuby what kind of thing we want. In this case it's a label, or piece of text. Our command is now "Hey! I need you to put a label on the screen!"

`<<`  
This is called the "append" operator. We're using it to signal that what comes next is the thing we want on screen. Our command is now "Hey! The thing after this is the label I want you to put on the screen!"

`[640, 360, 'Hello World!']`  
This part is the instructions for the label we want.

The `[` symbol at the beginning means that we're starting a list (called an *array*) of things.

The first number, `640`, is the horizontal position of the label. Imagine the DragonRuby screen as a grid, with the bottom left being horizontal (x) position 0 and vertical (y) position 0. The maximum horizontal size is 1280, and the maximum vertical size is 720. Anything outside of that will be drawn off screen. `640` is therefore, halfway across the screen horizontally.

The second number, `360`, is the vertical position of the label; It is halfway up the screen height vertically.

The last part, `'Hello World!'`, is the text we want to put on screen. We signal to DragonRuby that it is text by putting single quote marks ( ' ) on either side of it. Anything inside of the quote marks will be treated as text, and all of it together is called a "string".

The last part, the `]` symbol, is telling DragonRuby that we're done with our list.

Each individual part of the list is separated by a comma and a space. This is how DragonRuby tells the individual parts of the list apart.

The label drawing part of DragonRuby, `args.outputs.labels`, is expecting a list just like this one, with those numbers and that string, all in that order. We use `<<` to send that list into it.

So our final command, `args.outputs.labels << [640, 360, 'Hello World!']` is read by the computer as "Hey! I want you to put the text 'Hello World!' on the screen at horizontal position 640, and vertical position 360. I'm doing this by appending an array with what I want to `args.outputs.labels`.

***

To review:
- We ask DragonRuby to write text on the screen using `args.outputs.labels`.
- We do this by appending ( `<<` ) an array with the information we want to `args.outputs.labels`.
- The array is contained by the `[ ]` bracket symbols, and each part is separated by commas.
- The first two parts of the array are the location of the text on screen.
- The last part of the array is the text we want to write. It is all surrounded by single quote ( ' ) marks.
- The minimum horizontal position is 0. The maximum horizontal position is 1280
- The minimum vertical position is 0. The maximum horizontal position is 720.

Try playing around with the numbers and text in the array. You should notice that the position of the text on screen changes, or the words change. Remember that the screen will only change when the file is saved.

Next, we'll explore how to get a square onto the screen.

***

To be Continued...
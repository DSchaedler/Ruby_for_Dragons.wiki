_By Dee Schaedler_

This tutorial assumes that you have never programmed before. If you have programming experience, the [Ruby on Wings tutorial](https://github.com/DSchaedler/Ruby_for_Dragons/wiki/Ruby-on-Wings) will provide an overview of the Ruby language for use with DragonRuby.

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

# Step 1

***
To be Continued...
I'm no coder, but I learned a ton about scripting simply by customising [Mathieu Chaptel's amazing Pie Menus](https://github.com/mchaptel/TBScripts/tree/master/PieMenu) for my own use. 

I've always loved radial menus and the sheer efficiency of gesture-based actions and tool selections. Anyone who's used them in other programs knows just how much swipe/gesture-based selection eclipses the traditional method of clicking toolbars and menus for every single operation. It's like hunt-and-peck typing vs court-reporting stenography; the speed gains alone are amazing.

When I saw [what Mathieu had built](https://twitter.com/mathieuchaptel/status/1390744000433463299), I wanted to immediately incorporate it into my Harmony workflow. Now, since customising it and making several of them to suit my own needs, I can barely work without them.

## What is it?
The Pie Menu is basically a circular toolbar with various tools arranged on the outer edge. 
Here are the first five I made for my own most frequently used tools, each one for a different aspect of the program. btw you can install these (see 'Prerequisites' below) and start using them right away if you want to!

![5 originals](https://i.imgur.com/aqm1cj3.jpg)

Here's my Timeline Pie Menu with Harmony's timeline playback controls as well as extending exposure, clear-and-pull exposure and adding/duplicating drawings.

![Timeline Pie](https://i.imgur.com/D1ce0ZP.gif)


To use it: 
* you assign it a shortcut key 
* press that key 
    * the menu appears under your cursor 
* You can then simply click a tool to select it
* Smile-scream

As you start using radial menus, you'll soon find that you don't even need to click the tools; just swipe your cursor over the tool you want. The menu will disappear leaving you with the tool you swiped. In no time at all, you're swishing and swiping tools and actions (and even your own scripts), hitting new heights of speed and productivity. 

***

# Pre-requisites
1. [OpenHarmony](https://github.com/cfourney/OpenHarmony/) is the open-source library on which the Pie Menus and tons of other great tools and plugins are built. You'll need this framework to run the Pie Menus. 
    * [Download](https://github.com/cfourney/OpenHarmony/releases/) the latest here under Assets (just grab the zip if in doubt). 
    * Unzip it into your `/scripts/` folder. You should now have an openHarmony folder in there. Here's what it looks like on Windows.
![openHarmony folder](https://i.imgur.com/s4ANzLj.png)
2. [ScriptsShortcuts](https://github.com/mchaptel/TBScripts) is the next requirement so you can assign a keyboard shortcut to each Pie Menu. By default, your scripts can't have keyboard shortcuts assigned, but this script lets you do it! 
    * The difference with this one is you'll add it to your `/packages/` folder. If you don't already have a `/packages/` folder, you can just create it and unzip. It looks something like this on Windows.
![packages folder](https://i.imgur.com/gbNyOmh.png)
3. [AP_PieMenus](https://github.com/35743/HarmonyScripts). 
    * On that page, click `Code > Download ZIP`.
    * Unzip into your `/scripts/packages/` directory.

    These are my customised versions of the PieMenu! There's seven of them so far.
    ** Animation - frequently used animation tools, like onionskin, light table, autokey on/off, scale/translate/rotate, etc
    ** Selection - select, Save, undo/redo, delete, cut/copy/paste
    ** Painting - paintbrush, repaint brush, eraser, repaint bucket, paint behind, paint unpainted
    ** Node View - common nodes for scene setup, like peg, camera, composite, enter/exit groups
    ** Effects - my most used effects nodes include: cutter, refract, blur, transparency, turbulent noise, etc
    ** Timeline - frequently used Timeline tools and actions, including playback, exposure and drawings
    ** Onionskin - NEW! Key/Breakdown/Inbetween marking, flipping and onionskin. More importantly, looks like an onion slice!

![Onion Pie!!!!!11](https://i.imgur.com/I0nEIqR.png)


## Shortcut Keys
You may be a keyboard shortcuts fiend and you may think you're pretty fast and efficient, but like me, you've probably bumped up against the ceiling of how many keyboard shortcuts you can fit on your keyboard, and in your brain, particularly if you jump around to other programs with all their own shortcut keys. 

By assigning say, the B key, to your "Brushes" pie menu in Harmony, you've condensed a bunch of your painting tool shortcuts into a single key. B now gives you access to eight separate tools and actions, like Repaint Bucket, Paint Behind, Paint Unpainted, Unpaint, Repaint Brush, Eraser, etc. You've now freed up all those tools' keys for other stuff (maybe for more and more and more and more pie menus)!


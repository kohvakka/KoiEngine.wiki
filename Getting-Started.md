# Getting Started!

## What do I need?

- Computer running Windows 7 or later.
- [DirectX sdk](https://download.microsoft.com/download/A/E/7/AE743F1F-632B-4809-87A9-AA1BB3458E31/DXSDK_Jun10.exe).
- [Microsoft Visual c++ 2010 express](http://download.microsoft.com/download/1/D/9/1D9A6C0E-FC89-43EE-9658-B9F0E3A76983/vc_web.exe).
- [Latest release of KoiEngine](https://github.com/TheKooxd/KoiEngine/releases).
- Some kind of interest in game coding.

## Setting things up

Download all things by provided links. Please note that when downloading KoiEngine you need to scroll down to bottom of the page (Here is good time to read the patch notes!) and click Source code (zip).

When all things finish to load startup DirectX sdk installer and install the sdk. After that install Visual c++. If some wierd errors occure, google is your friend. After software installation make folder for your engine files and unzip source code to that folder.

## Hello wor..rectangle!

Double click on "Chili DirectX Framework.sln".

![sln](http://puu.sh/niq49/ee3a97ddca.png)

Microsoft Visual C++ 2010 Express will launch. Wait for the bottom-left corner to say "Ready" before doing anything.
In the left you have a bar called "Solution Explorer". Double-click "Chili DirectX Framework", then Source Files and then Game.cpp.

![Solution Explorer](http://puu.sh/niqdh/90d59d7d16.png)

Game.cpp will open. Scroll down the code until you find ``void Game::ComposeFrame()``.

![ComposeFrame](http://puu.sh/niqie/07d7f9d257.png)

Don't mind about things written on the function. Only thing you need to know is that everthing between curly brackets ``{}`` is executed when engine draws a frame. Leave everything be, just press "f5" on your keyboard. Visual C++ will take the code and compile(The compiler reads thru code and checks for errors) it and build an exe file and run it automatically. This is what should pop-up:

![GAME](http://puu.sh/niqvN/6d3e958f01.png)

Now you want to draw something yourself? KoiEngine uses function call ``lineRight()`` to draw line facing right or rectangle facing right. Write following code to ``ComposeFrame()`` after ``loadEnt()``: ``lineRight(60,400,400,255,255,255,120);``

![Rect](http://puu.sh/niqIt/9b4b614ab5.png)

Now hit ctrl+S on your keyboard to save your change and hit "f5" again to run program with new line of code.

![RectSpawn](http://puu.sh/niqMz/4cfe0432fb.png)

As you see that command spawned white rectangle on coordinates 400x400. Graz m8! You just draw your first object using KoiEngine! If you want to learn more about line() functions, check this wiki page: [line()](https://github.com/TheKooxd/KoiEngine/wiki/line()).
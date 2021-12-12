# Overview

This goes through the basics of the Nameless Engine. I don't know if calling this is engine would be the correct term but it is built using the FNA game framework and should also work with MonoGame too (but I haven't tested that).

The purpose of this thing is to allow you to quickly get a game going but with the freedom to code it in your own style. It has a few builtin features to help with that.

- UI helper classes for both sprites and text
- Screen scaling with a few pixel mode options (perfect, fit, and stretch to fit)
- A simple scene manager
- A way to load .wavs and .pngs from folders so you can draw them later
- A controller input system
- A keyboard input system
- A sound system with for Both BGM and sound clips
- A module system (for objects that need to persist between scenes)

# Setting Things Up

You'll need the FNA framework in order to use the Nameless Engine: [Download](https://fna-xna.github.io/download/)
Make sure you set the framework up as instructed (you'll need the DLLs for FNA, FAudio, FNA3D, and SDL2). Once you have those,
you can use the Nameless Engine.

# Running a Minimal Example To Get a Black Window
  
    using System;
    using System.Collections.Generic; 
    using System.Linq;
    using System.Text;
    using System.Threading.Tasks;
    using Microsoft.Xna.Framework;
    using Microsoft.Xna.Framework.Graphics;
    using NamelessEngine; 

    public static class Program
    {
        /// <summary>
        /// The main entry point for the application.
        /// </summary>
        [STAThread]
        static void Main()
        {
            var onConstruct = new EngineOnConstructParameters(
                scenes: new SceneBase[] { },
                bgms: new Microsoft.Xna.Framework.Audio.SoundEffect[] { },
                clips: new Microsoft.Xna.Framework.Audio.SoundEffect[] { },
                moduleManager: new ModuleManager(new IModule[] { }),
                nativeScreen: new NativeScreen(640, 360),
                tileSize: new Point(8, 8),
                maxControllers: 4
            );

            var onLoad = new EngineOnLoadParameters(
                loadTextures: graphicsDevice => new Texture2D[] { },
                setInitialScene: context => { },
                isInitFullScreen: false
            );

            using (var game = new Engine("Awesome Game", onConstruct, onLoad, new EmptyDebug()))
                game.Run();
    }

# Notes

- Currently the max controller count can be no more than 4. Some tweaks and testing needs to be done to (possibly) change this limitation.
- The minimal example obviously doesn't do anything but it should at least give a good idea of how to initialize a game.
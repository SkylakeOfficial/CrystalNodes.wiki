# How to apply Crystal Nodes?

If you install and enable the plugin at first, you may see a blueprint graph like this:

<img width="441" alt="Wiki 1" src="https://github.com/SkylakeOfficial/CrystalNodes/assets/60763730/700579dc-f644-4388-980d-bdd80103e779">

This just looks ok, but we have a better background brush for the blueprint graph.
To apply the brush:
1. Turn on the visibility of plugin content

<img width="151" alt="Wiki 2" src="https://github.com/SkylakeOfficial/CrystalNodes/assets/60763730/b4718496-c3a5-4ef1-a92c-2c46b4c83565">

2. Locate the slate brush `GraphBackground`

<img width="526" alt="Wiki 3" src="https://github.com/SkylakeOfficial/CrystalNodes/assets/60763730/3eea8a1e-da9d-469f-957d-f9196594b81b">

3. Copy the content of the brush to Editor preferences then disable the grids:

<img width="459" alt="Wiki 4" src="https://github.com/SkylakeOfficial/CrystalNodes/assets/60763730/a95c820f-f4f2-435f-968c-0b51e810fe13">

Congrats! Now you have a fancy editor background!

# Get tired of fancy stuff? You can turn it off!

Toggle those fancy effects at your project settings.

<img width="335" alt="Wiki 5" src="https://github.com/SkylakeOfficial/CrystalNodes/assets/60763730/31d61354-5ce6-487e-aade-df423a9dc522">


# Limitations

* ~~In Blueprint graph with any kind of viewports but UI-domain material viewports, the dynamic parameters of node material (MousePos, ViewPos, etc) won't update properly.~~ The material parameter now updates properly in all windows EXCEPT BP graph that's docked to the main window. 
Why? Because in this case the graph doesn't access any valid Material Parameter Collection Instance. It always use the default MPC value. We can do nothing but leave it not updated.

* I was about to implement a gradient effect based on the polar angle of the mouse, but the `Atan2` function does not work with viewports either even if I use custom hlsl. That is to say the material of nodes is lack of completion. You can build your own materials for nodes if you like.

* The plugin introduces `uassets` to the project, which means it won't be compatible with UE 4.x. If you insist, however, creat the same assets with the same directory in 4.x editors, The plugin should work.
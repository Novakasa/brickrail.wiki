This page describes how to create a layout in brickrail and how to make trains run on them. Connecting physical devices to the virtual layout will be described in a later section.

# Creating a layout

Brickrail has two main layout modes. You can change modes by switching between the center tabs on the top of the viewport.
- "edit" mode is for editing the layout, adding trains or changing some block settings.
- "run" mode is for actually running your trains or manually switching switches. While trains are currently navigating the virtual layout, you won't be able to switch to "edit" mode.

To create your layout, make sure that you are in "edit" mode.

## Drawing track
You first start to create your layout by creating some track. In "edit" mode, right click and hold, then dragging the mouse over some cells will draw connected track. What tracks are drawn depends on which cells you move your mouse over. If you right click and hold over existing track, you will connect your new track to this track, which automatically creates switches.

You can also cross existing track using new tracks. Note that as long as one train reserves its track running over this crossing, no other trains will be able to run through the crossing. If you have bridges or tunnels in your layout, you may want to use different layers.

## Layers

At the lower right panel, you can add a new layer to your layout. This feature is intended to be used with multi-layered layouts. This can also help with modeling bridges or tunnels in the layout.

To connect track between layers, you will need to create a "portal". A portal can connect any two loose track ends with each other. To create a portal, left click on a loose track-end you want to connect, then click the "add portal" button in the inspector panel to the right. Then, click on another loose end track to create the portal. To create a portal to another layer, you need to switch layers after clicking "add portal", then click the other loose end.

## Creating blocks
Blocks are essential for train automation in brickrail. Only in a block, a train is able to stop or switch directions. While in a block, a train does not block track between blocks, which enables other trains to navigate these sections. Generally, for flexible operations you want to have as many blocks as you can fit your layout.

However, when planning your layout make sure that you can guarantee that all your LEGO trains will fit entirely within a block and that they are not too close to switches, so that a parked train will not interfere with other train routes.

To create a block, you first need to select a section of track that will be the basis of your block. To do that, left click and hold on a track segment, then drag the mouse over connected track until you have selected the section you want. Then release the left mouse button. You will notice the "create block" button in the inspector panel to the right of the viewport. Click this button, type in a name and click OK to create the block.

To change the block settings, left click the block. Note that depending on which side of the block you click, you will select a different version of this block. For every block there are two versions for the two different possible directions a train can enter this block. Which block you selected is evident by the "plus" or "minus" symbols rendered on the end of the block.

There are two checkboxes in the block inspector, "can stop" and "can flip".

Disabling "can stop" will disallow any train to stop in this block from this direction. This can be useful in automated operation when certain blocks represent bottlenecks in your layout. If a train where to stop there, many routes would be blocked for other trains, so to prevent that we can disable "can stop" on this block, thus only allowing trains to enter if they only pass this block or immediately change the direction after entering. This setting, as any block related setting only applies to this version of the track, so if the train enters from another direction, it will be allowed to stop if "can stop" is still checked on the other version.

Disabling "can flip" disallows a train to change direction in this block. This is intended to be used in combination with "can_stop" with blocks that are on a gradient, where it is important that the train never slows down in this block, making climbing gradients easier. Once again, this setting only applies to this direction of the block, so if a train enters from the other direction it may still be allowed to change direction.

## Trains

You can create a virtual train by clicking on a block and clicking "add train" in the inspector to the right. After entering a name for this train, the train will be created. Which version of the block you selected will determine which orientation the new train will have.

You can left-click the train to change its various settings.

The checkbox "can flip" determines whether the train is allowed to change directions when navigating the layout. This can help also when trains don't stop soon enough in blocks, because the sensor is at the back of the train when it is driving "backwards".


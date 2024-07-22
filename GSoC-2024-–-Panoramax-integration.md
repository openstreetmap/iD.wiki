# Panoramax
Panoramax view feature improves map exploration and gives users access to 360-degree imagery that enhances the mapping process and gives important visual context.  
The community gains access to a potent tool that improves map visualization and encourages increased engagement and participation in the mapping process.  
Live images can provide a lot of information that can be hard to determine, such as the weather or the terrain condition.

# Milestones

Important and mandatory Milestones

1. Design how to add Panoramax in iD, understand how image retrieval works and how best to implement it.
   
2. Write the new Panoramax layer in iD.
   - Codify the functionality of the basic layer
   - Viewing normal Panoramax photos
   - Displaying 360-degree Panoramax photos. 

3. Add functionality to the layer.
   - Be able to change the view by user name or date (like Google Maps does if it has multiple images of a place).

4. Integration with other UI elements.
   - Paste the id of the photos into the OSM tag.
   - Modify the UI to make it easier to enable all accessible street-level image layers in a given area (e.g., “enable all” button for street-level layers).

At each stage: write documentation, write tests, fix bugs, and check that everything is implemented correctly.

## Extended milestones.
If all the above activities are completed before the scheduled time, we can consider other features, such as:
- Adding new images directly from iD to Panoramax servers.
- Indicate in the user interface whether or not a specific service has images available in the specified viewport (e.g., by entering a “photo count” number next to the layer name).

See also [osm wiki](https://wiki.openstreetmap.org/wiki/Google_Summer_of_Code/2024).

# Implemented Features
You can activate the Panoramax Layer from the Street View List.

![](https://i.ibb.co/Jc41Xsq/first-Image.png)

With a high zoom level (15 or higher) photo bubbles (both 360 degrees and flat) are loaded and you can click them to show the photo and load the frame.

You can move within a 360 photo and the bubble header will follow the frame header; you can also move between images in the same sequence with arrows, keeping the same header and FOV between photos for a better experience.

The frame footer contains:
- A toggle to switch between standard definition and high definition photos.
- The date the photo was uploaded.
- A report button.
- Photo credits.

![](https://i.ibb.co/Sxdrf9y/short-Zoom.png)

If you zoom out, the layer will load sequences, so you can always see where photos are available.

![](https://i.ibb.co/mNN99sk/longZoom.png)

You can also filter sequences and pictures:
- By type (360/plane)
- By username
- By date (this will be updated in the future with a more intuitive slider)

![](https://i.ibb.co/jVMN85w/filters.png)
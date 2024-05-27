# Panoramax
Panoramax view feature improves map exploration and gives users access to 360-degree imagery that enhances the mapping process and gives important visual context.  
The community gains access to a potent tool that improves map visualization and encourages increased engagement and participation in the mapping process.  
Live images can provide a lot of information that can be hard to determine, such as the weather or the terrain condition.

# Milestones

Important and mandatory Milestones.

1. Design how to add Panoramax in iD, understand how the image retrieval works and how to best implement it.
   
2. Write the new Panoramax layer in iD.
   - Code base layer functionality
   - View Panoramax regular photos
   - View Panoramax 360 degrees photos 

3. Add Features to the layer.
   - Be able to change the view according to username or date (like Google Maps does if it has multiple images of one place)

4. Build integration for other UI elements.
   - pasting photos id into OSM tag.
   - Modify the user interface so that it is easier to enable every street level imagery layer that is accessible in a certain area ("enable all" button for the street level layers, for example)

In every step: write documentation, write tests, fix bugs and check if all is correctly implemented.

## Extended Milestones
If all of above task are completed before the scheduled time we can consider some other feature such as:
- Adding new images directly from iD to Panoramax servers.
- Indicate in the UI whether or not a specific service has images available in the specified viewport (for example, by placing a "photo count" number adjacent to the layer name).

See also [osm wiki](https://wiki.openstreetmap.org/wiki/Google_Summer_of_Code/2024).
# Address formats

iD has a file that specifies how the `address` field should be displayed around the world, this can be found [here](https://github.com/openstreetmap/iD/blob/master/data/address-formats.json).

For example, here is an address in the UK compared to one in Japan:

UK                         |Japan
:-------------------------:|:-------------------------:
![](https://i.glideservers.com/u/jam01f1c426-11c7-4fb5-88fe-139e81d470f8.png)  |  ![](https://i.glideservers.com/u/jam169a1cf9-4509-423c-b7fb-526061f95888.png)

As you can see, they are quite different and there would be no benefit in displaying the Japanese field in the UK, as most of the options are not used.

## Changing an address

iD has quite a few different address formats, but we don't have all of them. If you live in an area that we don't have or that you think is incorrect, here's how you can change it.

1. Clone the repository - more information [here](https://github.com/openstreetmap/iD/blob/master/README.md#cloning-the-repository)
2. Open [data/address-formats.json](https://github.com/openstreetmap/iD/blob/master/data/address-formats.json) with your favorite text editor.

### Changing an existing address

Let's say I want to add `State` onto the UK address, I would do this by:
1. Looking in the [address.json](https://github.com/openstreetmap/iD/blob/master/data/presets/fields/address.json) file, this shows us the complete list of values that `address-formats` will accept.
2. Locate the country I want to add it to, they are identified using their [Nominatim country code](https://wiki.openstreetmap.org/wiki/Nominatim/Country_Codes)
3. If it already exists, simply find and modify the country

Before             |  After
:-------------------------:|:-------------------------:
![](https://i.glideservers.com/u/jam7c2c560f-f7e3-457a-85e1-934e9af6b4ef.png)  |  ![](https://i.glideservers.com/u/jam1930b0e4-a33b-4c41-b1e1-399cce1e17cd.png)
![](https://i.glideservers.com/u/jam23a6b10d-738a-400c-a39f-b32e38370c8e.png)  |  ![](https://i.glideservers.com/u/jam68d16dc7-04dd-404e-a2fc-27795d457204.png)

### Positioning

The position that is used in `address-formats.json` is directly related to the position in the preset.
Here, I have moved `state` to the top line.

Before             |  After
:-------------------------:|:-------------------------:
![](https://i.glideservers.com/u/jam68d16dc7-04dd-404e-a2fc-27795d457204.png)  |  ![](https://i.glideservers.com/u/jam2768a1e2-6f25-4123-8448-e0206cddf235.png)

You can see how the `state` field is now at the top.

## Creating a new country field

This is similar to changing an existing one. Follow all the same steps as before, but instead of changing some code that is already present, we will add some.

1. Copy an existing preset for the correct structure, but updating things like the countryCode ([from Nominatim](https://wiki.openstreetmap.org/wiki/Nominatim/Country_Codes))
2. Change the format field - Each address type needs countryCode and format.

#### Example
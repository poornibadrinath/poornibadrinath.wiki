## Image maketh a map! 
_Cartogram and Mapbox Studio workshop_ 

Resources: 
[resources.zip](https://github.com/poornibadrinath/poornibadrinath.github.io/tree/gh-pages/resources)


## Getting Started: 

Here are a few resources you'll need before getting started:
- Mapbox account: Sign up for free at [Mapbox](https://www.mapbox.com/signup/)
- Quick intro to Mapbox Studio: While we’ll cover most topics in this workshop,[here’s a glimpse of how Mapbox Studio is structured.](https://www.mapbox.com/help/studio-manual/)

## How would it look?!


![image](https://user-images.githubusercontent.com/17887418/48644088-988f5100-ea07-11e8-86af-4b748e41e0c1.png)


## → Let’s head to 


## Cartogram: 

[Cartogram](https://mapbox.com/cartogram/)

- Choose any image that will act as a reference to the style.
- Upload the image in the viewer to get started.
- Move the colour detectors around to choose the colours you want to customise the map with. 
- and viola, you have a beautiful custom map! 🙂 
- Add that style to Mapbox Studio to customise it further more! 

![cartogram](https://user-images.githubusercontent.com/17887418/37541196-a778511a-297f-11e8-84ab-179905496615.gif)


## To Mapbox Studio: 

- Download the common image.

<img width="896" alt="screen shot 2018-11-15 at 8 45 59 pm" src="https://user-images.githubusercontent.com/17887418/48644162-c8d6ef80-ea07-11e8-9b03-1500317ccb20.png">


- Play around with cartogram and customise the map according to image.
- Click the `saved style` button to open your cartogram style on Mapbox Studio. 

![image](https://user-images.githubusercontent.com/17887418/48644412-7ba74d80-ea08-11e8-97ae-15ed59aab217.png)

## Mapbox Studio: 

### Customize your style

#### Style background and water
  - Click on the background layer in the layer list
  - When the layer panel opens, change the `Color` field to #dac8af
  - Click on `value options` and select `set value by zoom` 
  - Select zoom `15` and set the colour field to #eee5d7, so that when you zoom in, the background starts to change gradually from brown to beige, making rest of the elements on map pop up! 
  
![image](https://user-images.githubusercontent.com/17887418/48664309-b66dbc00-eac2-11e8-887f-6a35800a0688.png)


  - Click on the water layer in the layer list
  - When the layer panel opens, change the `Color` field to #a6b0ab, the water will look slightly darker than the background, making the layers easier to distinguish.
  - Click on the waterway layer in the layer list
  - When the layer panel opens, change the `Color` field to #a6b0ab

_Group the elements to the same type for easier editing and understanding of hierarchy_

![image](https://user-images.githubusercontent.com/17887418/48664319-dbfac580-eac2-11e8-9d7d-419985100efc.png)

#### Change fonts and options

![image](https://user-images.githubusercontent.com/17887418/48664329-0056a200-eac3-11e8-93da-1f325024ea2e.png)

- Click on the groups for the Properties to show up.
- Click on colour tab and set the values accordingly: 
      - Country labels: #696057 - State labels: #696057 - Marine: #8fbdea 
      - Place labels 1: #696057 - Place labels 2: #696057 - Road labels: zoom 6: #5c3b19; zoom 15: f7e1c5 - Transit: 6a6158  waterway and waterway: #e6f5fe
      - POI labels: #875c17
  - In the list of layers, select the layers you want the similar colours for and change the colours accordingly.
  - Change the `text halo color` field to #e0caab
  - Click on the font tab, upload the fonts provided and make the changes accordingly.
  - When the layer panel opens, make the changes to the font. `Tangledwood Tales`and `Bocklin regular` have a feel of old vintage maps and that's kinda the effect we are aiming here :) 
  
  ![image](https://user-images.githubusercontent.com/17887418/48669228-0762cc00-eb26-11e8-8529-4e780290e8df.png)

- You can also make changes to all the layers at once by filtering the layers you want and changing the properties at once. 
    - Change `Arial Unicode MS Regular` to `Tangledwood Tales` 
    - Change `Arial Unicode MS Regular` to `Bocklin regular` 
  - Change the colours and fonts of all layers according to the colour palette.
  
  
#### Style landuse

![image](https://user-images.githubusercontent.com/17887418/48669234-442ec300-eb26-11e8-9424-c78ce62f6cf7.png)

- Select both the `parks` and `national parks` layer
   - When the layer panel opens, select the field to #61a05a for national parks and #8dc392 for parks
  - Change the `1px stroke` layer to #000000
  
#### Style national boundaries

![image](https://user-images.githubusercontent.com/17887418/48664362-8541bb80-eac3-11e8-8196-cc8b7674bc5e.png)

- Select the layer `national` and set the colour #a88f6b. Select the disputed boundary and se the colour: 605039. 
- Follow the same steps to change the colours for the borders or if you wish, you can retain the colours the cartogram has picked out for them. 

#### Style roads

![image](https://user-images.githubusercontent.com/17887418/48664374-b4f0c380-eac3-11e8-8abf-af0b077d5597.png)

  - Select the layers `bridges`, `tunnels` 
  - Change the `color` to a29182
  - Select the layers `bridge case`,  and `tunnel case`
  - Change the `color` to #cebea4
  Split the road layers into two and filter only the ones you want in each layer. Roads like `primary`, `motorway` etc go in `roads major` and roads like `street`, `service` go in roads minor. 
  - Select the layers `road major` and `road minor`
  - Change the `color` to #a29182
  
#### Style buildings

![image](https://user-images.githubusercontent.com/17887418/48664386-e79abc00-eac3-11e8-93a9-7d7a67d0b25b.png)

  - Click on the building layer in the layer list.
  - Change the `Color` field to #cebea4. 
  - Change the `1px stroke` field to #90764c
   

#### Icons and patterns: 

- Create a custom set of icons using the maki icon editor. 
![image](https://user-images.githubusercontent.com/17887418/48664388-fda87c80-eac3-11e8-8397-958569051b50.png)

- Download the svgs and load it in Studio icon set. Set the icons for poi layer as `{maki}-11`

![image](https://user-images.githubusercontent.com/17887418/48664411-3b0d0a00-eac4-11e8-8e1a-a37d77a271be.png)

## Add interactivity to the map: 

### Here's how to host your map on a page and add some interactivity! 

Method 1: [JS Fiddle](https://jsfiddle.net/)
 - Copy the code and run it on the html panel and check the result! You can see how the map looks! 
 - Change the access token and the style url to reflect your customised style and run it again and Viola! You can see how your map looks! 

Method 2: 
- Follow the [git tutorial](https://pages.github.com/) to host the webpage.
- Once you have your web page ready, head to the [Mapbox Gl Examples](https://www.mapbox.com/mapbox-gl-js/example/mapbox-gl-directions/)
- Copy the example code for display driving directions and update your index.html page with the code. 
- Replace the access token and the style url of the default map to the ones of your studio style and commit the changes. 
- Within minutes your changes are live online! 

![image](https://user-images.githubusercontent.com/17887418/48664421-609a1380-eac4-11e8-8dca-6dba6e3d4477.png)

- You can explore the gl examples more and play around with it to see what more interativity to add. 
- You can also play around with your own [tilesets and datasets](https://www.mapbox.com/studio/datasets/) using the tileset and data editors on Mapbox Studio to create and upload your own data! 

## Share your map with us! 

Make your own custom map using [Cartogram](www.mapbox.com/cartogram) and [Studio](www.mapbox.com/studio) and share it with us using hashtag #SotMAsia18/#sotmasia18

## More tutorials and help
- Check out the [Mapbox Studio Manual](https://www.mapbox.com/help/studio-manual/) for more guides
- Check out the [Mapbox GL JS examples](https://www.mapbox.com/mapbox-gl-js/examples/) to see how to make these maps interactive


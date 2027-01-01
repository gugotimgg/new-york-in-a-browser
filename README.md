# I put New York in a browser tab

[![Watch the one-minute video. Left: a real photo of Joe's Pizza on Carmine Street. Right: the same spot in the game.](images/video.jpg)](https://youtu.be/YghXe9eC13A)

*Click the picture to watch the one-minute video.*

The left half is a photo of Joe's Pizza on Carmine Street. The right half is my game, seen from the same spot.

**[Play it here](https://ny.minitrip.ai)**. It's free, it runs in the browser, and there is nothing to install. You can walk, drive or fly around, and go inside some of the places.

People keep asking whether AI made the whole city. It didn't. This page shows which parts are public data, which parts AI drew, and which parts are wrong. It's a write-up with pictures. The game's source code is not in this repo.

## Thank you, Bike Around NYC

We had been trying to build New York for a while. We made [a guide to its film and TV locations](https://cntripguide.com/discover/nyc), a game in Unity, and a version on Google's 3D map. The 3D ones never looked the way we wanted.

In December I saw a video of [Ride a bike through New York](https://bikearoundnyc.com) by [Anmol Tukrel](https://x.com/anmoltukrel). The 3D looked so good that I wanted to try again, and with Claude Opus 5.6 I thought we could get there too. Thank you, Anmol. If you haven't tried it, go and ride it.

None of its code or assets are in this game. I built this version with Claude, starting from the city's public data: the code, the walking, driving and flying, the GTA-style way you get in and out of cars, the missions, and the rooms you can go into.

Not every piece is ours. The cars, Microsoft's pedestrians and the Met's 3D scans were made by other people who share their work openly. They're listed under [Credits](#credits).

## Where everything comes from

| Source | What it gave me |
| --- | --- |
| **Open data** | 130,000+ buildings, streets, street names, about 90,000 street trees, 19,000 fire hydrants, 21,000 real shop names |
| **Real photos** | Reference for shopfronts and interiors |
| **Gemini images** | 20 kinds of building wall, the fronts of landmarks, character art |
| **Tripo (image to 3D)** | Eight characters, a T. rex skeleton, a blue whale, an elephant, a moai |
| **Real 3D scans** | 128 pieces from the Met, plus a Triceratops and a mammoth from the Smithsonian |
| **Code** | Bridges, interiors, signs, awnings, fire escapes, lighting |
| **Free asset libraries** | Pedestrians, motion capture, taxis, the sky |

## 1. The city is open data

![An aerial photo with building outlines, the city's plain 3D shapes, and the same view in the game](images/city-data.jpg)

New York City publishes a 3D model of its buildings, and anyone can download it. It dates from 2014. For buildings that went up later, I took the outline and the height from newer city data and OpenStreetMap and built them up from there.

Streets, trees and hydrants come from city datasets too. Shop names come from OpenStreetMap and the health department's restaurant inspection list.

At this stage the shapes are right, but every building is plain gray.

## 2. AI drew the walls

![Twenty building walls drawn by Gemini](images/walls.jpg)

Gemini drew 20 kinds of wall: brownstone, red brick, glass tower and so on. Each building gets one based on when it was built, which neighborhood it's in and how tall it is.

So an ordinary building has the right shape in the right place, but the wall is a good guess. It isn't a picture of that building.

## 3. Landmarks get more care: Joe's Pizza

![Four steps: a photo, a front view drawn by Gemini, the 3D shape, and the finished shop in the game](images/joes-front.jpg)

1. **Photo.** It was taken at an angle, with branches across it, so it can't go on a wall as it is.
2. **Gemini** uses the photo as a reference and draws the front straight on.
3. **Code** builds the sign, the awning, the ledge and the fire escape as separate 3D shapes, so each one casts its own shadow.
4. **In the game.** I worked out where the photographer stood and put the game camera there. That's how the picture at the top lines up.

## 4. Inside the shop

![Inside Joe's Pizza in the game, with numbers on each part](images/joes-inside.jpg)

1. **Cal, Mei and Nia:** Gemini drew them, Tripo made them 3D.
2. **The line and the staff:** Microsoft's free character library.
3. **Counter, fridges, lamps and tin ceiling:** built in code while looking at photos of the shop.
4. **Menu and sign lettering:** also code. AI still garbles small text, so I don't let it write any here.
5. **Light and shadow:** worked out ahead of time in Blender, then loaded by the page.

Three more rooms, built the same way. None of them has a photo pasted on a wall.

**Lombardi's**

![Lombardi's: photo and game](images/lombardis.jpg)

**Katz's Delicatessen**

![Katz's Delicatessen: photo and game](images/katzs.jpg)

**McSorley's Old Ale House**

![McSorley's Old Ale House: photo and game](images/mcsorleys.jpg)

## 5. One drawing becomes a person

![A character drawn by Gemini, turned into a 3D shape, colored, and standing on the street](images/character.jpg)

Gemini draws the character. Tripo turns the drawing into a 3D model with color. The model arrives frozen and far too detailed for a browser, so I simplify it and give it a skeleton. The walking and sitting come from motion capture of real people.

The blue whale in the natural history museum was made the same way.

![A blue whale drawn by Gemini, and the 3D version hanging in the museum](images/whale.jpg)

## 6. The museum pieces are real scans

![The sculpture court in the game](images/met.jpg)

The Met publishes 3D scans of works in its collection. The game has 128 of them, and you can walk around each one. The Triceratops and the mammoth in the natural history museum are Smithsonian scans.

## What's wrong with it

- It's Manhattan plus parts of Brooklyn and Queens. There's no Bronx and no Staten Island.
- Most ordinary buildings don't have their real walls.
- Traffic and pedestrians are simulated, not live.
- The ground is flat. The real city has hills.
- Small lettering drawn by AI turns to gibberish up close.
- The awning at Joe's looks purple from the side. The real one doesn't.

This page covers the city, the buildings, the eight original characters and the museums. It doesn't cover the other characters, the music or multiplayer.

Which street or shop should I do next? [Open an issue](../../issues) and tell me.

## Credits

**Inspiration**

- [Ride a bike through New York](https://bikearoundnyc.com) by Anmol Tukrel

**City data**

- [NYC 3D Model](https://www.nyc.gov/content/planning/pages/resources/datasets/nyc-3d-model), NYC Department of City Planning
- [NYC Open Data](https://opendata.cityofnewyork.us): building footprints, roadbed and street centerlines (OTI), 2015 Street Tree Census (Parks), hydrants (DEP), restaurant inspection results (DOHMH)
- Aerial imagery: City of New York and USGS
- Some newer buildings, streets and shop names: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL

**Photos** (all cropped)

- [Joe's Pizza, Greenwich Village, NYC](https://commons.wikimedia.org/wiki/File:Joe%27s_Pizza,_Greenwich_Village,_NYC.jpg) by Steam Pipe Trunk Distribution Venue, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). Also the reference for the Gemini drawing of the shopfront.
- [Inside Lombardi's Pizza](https://commons.wikimedia.org/wiki/File:Inside_Lombardi%27s_Pizza.jpg) by City Foodsters, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/)
- [Katzdeli 04](https://commons.wikimedia.org/wiki/File:Katzdeli_04.jpg) by Doc Searls, [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/). `images/katzs.jpg` is shared under the same license.
- [New York City, 17 May 08](https://commons.wikimedia.org/wiki/File:New_York_City,_17_May_08_(2501572821).jpg) by Jazz Guy, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/)

**3D and motion**

- The Metropolitan Museum of Art, Open Access, CC0
- [Smithsonian 3D](https://3d.si.edu), CC0
- Pedestrians and motion capture: [Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox), MIT
- Traffic: [Andrew Duong](https://sketchfab.com/3d-models/d4c035d5857f4b49baf2ee27f7051a16) and [David_Holiday](https://sketchfab.com/David_Holiday) on Sketchfab, CC BY, modified
- Cars you can drive: reworked from models shared on [Sketchfab](https://sketchfab.com). CC BY-NC-SA: Ddiaz Design, vecarz, VTX. CC BY: 3D Cars Studio, 3DCars4U, 007, Alien1974555, Antonis_zks, Black Snow, BMW'S Lost Proxy, Ddiaz Design, DisneyCars, fvrenbld, Galaxy Car Showroom, GY4N Models, ItsDiyor, kevin (ケビン), Marlinjinx, MattDoesBlender, Merc_TV, Mona x Supercars, toddeppe, vecarz. Sketchfab free license: Alborz Darian, geyges
- Sky and ground materials: [Poly Haven](https://polyhaven.com), CC0

This is an unofficial, non-commercial project. The shops and museums shown here are not involved in it.

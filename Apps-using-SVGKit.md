### iOS apps (iPhone/iPad/iPod Touch)

#### "CAPC iPad app"
 * Description: The Companion Animal Parasite Council (CAPC) - iPad app shows an up to date map of the US and pet parasite occurances. It provides push notifications when your pet might be in danger of catching a parasite and shows historical data to judge if your pet needs a shot when you travel. 
 * URL: https://www.capcvet.org/expert-articles/educate-clients-with-the-capc-ipad-app/
 * Screenshots:
 
![screenshot](http://a1.mzstatic.com/us/r30/Purple6/v4/08/37/b4/0837b4df-df97-eef2-2778-ec0256940a29/screen480x480.jpeg)
![screenshot](http://a5.mzstatic.com/us/r30/Purple/v4/90/7f/79/907f798c-3945-1620-9db7-13dcfb4c6374/screen480x480.jpeg)
 * Uses SVGKit: All maps are drawn with SVGKit (Overview of US states & state details including counties - did you know that Texas is divided into 254 counties? I sure didn't) 
 * Status: LIVE

#### "Giddyfingers™ - The official Giddyology creator"
* Download: http://bit.ly/giddyfingersapp
* Uses SVGKit: To render Giddy Icons! 
* Status: LIVE

#### "Buzzy Bots - draw funny robot voices on your iPhone or iPad"
* Download: https://itunes.apple.com/us/app/the-robot/id936654216?ls=1&mt=8
* Screenshot:
![Buzzy Bots Teaser Image](https://dl.dropboxusercontent.com/u/15984873/BuzzyBots/banner2.png)
* Uses SVGKit: The entire UI is based on SVG images - except text and drawing traces. The Buzzy Bots are animated CGLayers, easily accessible by virtue of SVGKit.
* Status: LIVE

#### "Gumdrops * beats so sweet you're bound to get ill."
* Download: https://itunes.apple.com/us/app/gumdrops-*-beats-so-sweet/id732635007?ls=1&mt=8
* Screenshot:

![Gumdrops Teaser Image](http://a5.mzstatic.com/us/r30/Purple5/v4/03/48/ac/0348ac75-bc56-9b9f-df72-01dba573e4f0/screen480x480.jpeg)
* Uses SVGKit: All interface elements and icons are .svg and displayed via .UIImage
* Status: LIVE

#### "Teüna - A beautiful chromatic tuner"
* Download: https://itunes.apple.com/us/app/teuna-beautiful-chromatic/id721133960?mt=8&ign-mpt=uo%3D4
* Screenshot: ?
* Uses SVGKit: ?
* Status: LIVE

#### "MyEarthApp"
* Download: n/a (sign-up for alpha-test: http://myearthapp.com)
* Screenshot: http://t-machine.org/wp-content/uploads/select-india.png
* Uses SVGKit: Maps SVG of world countries onto a 3D globe, using SVGKExporterNSData (converts the SVG into a transparent OpenGL texture)
* Status: in development

#### "Trinity Leeds"
* Download: https://itunes.apple.com/gb/app/trinity-leeds/id617015600?mt=8
* Screenshot: http://a3.mzstatic.com/eu/r30/Purple6/v4/f1/ff/53/f1ff53ff-3371-432f-571f-fb051f5f6e0b/screen568x568.jpeg
* Uses SVGKit: Interactive map of the building, every room tappable, with animated Route Finder
* Status: LIVE

#### "Route.nl (free Dutch app for hiking & cycling in The Netherlands, Belgium and Germany)"
* Download: https://itunes.apple.com/nl/app/route.nl/id648322019?mt=8
* Screenshot: ![Route.nl screenshot](http://a5.mzstatic.com/eu/r30/Purple3/v4/97/4f/9d/974f9d67-df52-40fd-e3d3-62c091441f66/screen322x572.jpeg)
* Uses SVGKit: Uses the library in the turn-by-turn routing description and the interactive map view, to display several icons. 
* Status: LIVE

#### "Elie - Your next mobile photography assistant."
* URL : http://elie.camera
* Screenshot: ![screenshot](http://elie.camera/assets/images/scr_main_small.jpg)
* Uses SVGKit: Almost all images are svg and displayed via .UIImage or SVGKFastImageView. 
* Comment : Plenty of images are used. But surely, amazingly, dramatically reduced app capacity down to 14~15mb. Modifications or the update is very easy.
* Status: LIVE

### macOS apps

#### "Thimble - Gesture-based shortcuts for mac design apps"
* URL: https://thimblemac.com
* Screenshot: ![thimble-screenshot](http://i.imgur.com/BVutitW.gif)
* Uses SVGKit: I use [maddthesane's fork of SVGKit](https://github.com/MaddTheSane/SVGKit) for macOS support. The tool selection icons for certain apps are svgs, making use of SVGKLayer and shouldRasterize for animation performance. 
* Status: In Beta.
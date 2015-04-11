SVGKit is an image library, so rather than Unit Tests we have a large set of sample SVG's that we use to check everything is working OK. All the images are included in the "Demo-iOS" app (that comes with SVGKit).

**Whenever you make a code change, always run Demo-iOS before submitting a Pull Request. Look at the images that might be affected by your code change, and check they have worked, and haven't broken anything!**

### Adding Test Suites

If you have *many* images to add at once (hundreds) then there's a different technique which lets you add an entire folder at once.

Please contact a maintainer and ask for advice on this - we generally avoid it. It's very easy to mess-up due to multiple bugs in Xcode!

## Adding new images

If you find an image you want to test, or share for others to test, add it like this:

1. Add the file to the "Demo-iOS" XCode project in: "Demo-Samples/SVG" (Xcode should automatically copy it into the real folder for you at same time)
1. Find the "Licenses.plist" file
1. Decide which section your file is in - e.g. part of the SVG Spec? Or a file you're contributing?
1. Copy an existing entry, and paste it into the relevant section.
  1. **NB: some 5-year-old bugs in Xcode that Apple refuses to fix mean this will usually paste as a CHILD of the place you paste it, so you need to select the parent when pasting**
  1. **NB: also, you MUST expand the parent before pasting, or Xcode does something else even more annoying**
1. Use any unique name for the new entry
1. Edit the properties of your new entry as appropriate
  1. AT LEAST set the "Source File Name" to be the exact filename (it will be loaded locally when the app is run)
  1. OR set the "Source URL" to be the exact URL on the web to this file (it will be downloaded on-demand every time someone runs the app)

...re-build and run Demo-iOS. Your image will now appear in the relevant section. Click on it, and it should render in SVGKit.

### Optional: Add a preview image

The preview images are "correct" versions - they show what the image SHOULD look like (with a correct SVG renderer).

1. Open your image in Inkscape
1. Shift-Ctrl-E (or File - Export as Bitmap)
1. Use "Page" as the setting, and leave everything as defaults. Inkscape will get it right.
1. Take the exported PNG and drag/drop it into Xcode, in the Demo-iOS project, in "Demo-Samples/Saved Bitmaps"

...Demo-iOS will automatically find your PNG, if it has the exact same filename as your SVG (differing only in the file-extension).

## Current images

Because we're including the images in the project, they have to be Public Domain / Creative Commons / Open Source / similar license. Current examples:

 - The official SVG Spec contains about 15-20 images for comparison/testing.
 - Whenever someone finds a new bug, we ask them to donate (or create) a simple example image we can include
 - Various famous / complicated / typical SVGs found on the internet and confirmed as Public Domain or similar

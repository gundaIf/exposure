# Cam Studio

One place for the things I do with my photos. Add a photo once and switch between the tools.

- **Exposure** turns the camera data inside a photo into its caption.
- **Within** finds the colours inside it and names them after real pigments.

- Exposure: https://gundaif.github.io/cam-studio/
- Within: https://gundaif.github.io/cam-studio/#within

Both work in the browser on phones, iPads and computers. Photos are never uploaded.

## Exposure: what goes in the caption

- The brand's logo and the model, with the lens when it adds something
- The app that took it, on phones, when the app signs its photos
- Focal length, aperture, shutter speed and ISO
- Exposure compensation and flash, only if they were used

The date is there too, switched off to start with.

Apps sign their photos in the Software or XMP CreatorTool tag. The phone's own camera doesn't, and neither do some other apps, so the App row can also be typed in. Apps it knows by name are in the `APPS` list in `index.html`.

Anything can be edited, switched off or typed in by hand.

Turn on **Colours** under Frame to set a thin strip of the photo's own colours beneath it. They are the same ones Within finds, in the same number.

On phones the focal length is the 35 mm equivalent. Lens starts switched off because the focal length already says which camera it was, and so does aperture because it is fixed on most phones. Location is never shown unless you turn it on, and saved images carry no hidden data at all.

## Within: the colours

Pick 4 to 16 colours, tap one to copy its hex, or save them as a poster.

Each colour is chosen for being unlike the ones already picked, so a small yellow flag in a grey street gets its place. Anything covering less than about 0.1% of the image is left out as noise. Names are matched to a list of about 130 pigments by how close the colours look, not by exact value.

The naming approach was inspired by [Meditations in Color](https://meditationsincolor.com) by Pixel Symphony.

## What it opens

JPEG, HEIC, PNG and WebP. Raw files don't work yet.

Use originals. Copies from WhatsApp, Instagram and screenshots have usually lost their data.

## Logos

Apple, Canon, DJI, Fujifilm, Google, Honor, Huawei, Leica, Motorola, Nikon, Nokia, OnePlus, Oppo, Panasonic, Ricoh, Samsung, Sony, Vivo and Xiaomi. Other brands are written out. Type a brand's name in the Brand row and its logo appears.

The marks come from [Simple Icons](https://simpleicons.org) (CC0), [theSVG](https://thesvg.org) (Canon, MIT) and Wikimedia Commons (Ricoh). They are trademarks of their owners, used only to say what took the photo.

## Run it

Serve the folder and open `index.html`. No build step. The one dependency is `vendor/heic-to.js` ([heic-to](https://github.com/hoppergee/heic-to), LGPL-3.0), loaded only when a browser can't open HEIC by itself.

Phone model codes live in the `NAMES` list in `index.html`. If your phone shows up as a code, add it there.

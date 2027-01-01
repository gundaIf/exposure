# Exposure

Turn the camera data inside a photo into its caption.

- Site: https://gundaif.github.io/exposure/

Choose a photo and Exposure reads what the camera saved in it, sets it as a caption, and gives you back a finished image. It works in the browser on phones, iPads and computers. Photos are never uploaded.

## What goes in the caption

- The camera or phone, and the lens when it adds something
- The date
- Focal length, aperture, shutter speed and ISO
- Exposure compensation and flash, only if they were used

Anything can be edited, switched off or typed in by hand.

On phones the focal length is the 35 mm equivalent, and aperture starts switched off because it is fixed on most of them. Location is never shown unless you turn it on, and saved images carry no hidden data at all.

## What it opens

JPEG, HEIC, PNG and WebP. Raw files don't work yet.

Use originals. Copies from WhatsApp, Instagram and screenshots have usually lost their data.

## Run it

Serve the folder and open `index.html`. No build step. The one dependency is `vendor/heic-to.js` ([heic-to](https://github.com/hoppergee/heic-to), LGPL-3.0), loaded only when a browser can't open HEIC by itself.

Phone model codes live in the `NAMES` list in `index.html`. If your phone shows up as a code, add it there.

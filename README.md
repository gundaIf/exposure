# Cam Studio

Every photo you take carries two things you rarely see: how it was shot, and the colours it's made of. Cam Studio shows you both, and gives you something good-looking to share.

**[Open Cam Studio](https://gundaif.github.io/cam-studio/)**

It's free and runs in your browser, on a phone, iPad or computer. There's nothing to install and no account. Your photos are never uploaded.

![A photo of a pagoda in Cam Studio, with a strip of its colours and a one-line caption under it: Ricoh GR III, 28 mm, f/5.6, 1/250 s, ISO 800](docs/exposure.jpg)

## Try it in a minute

1. Open [Cam Studio](https://gundaif.github.io/cam-studio/) and choose a photo. On a computer you can also drop it on the page or paste it.
2. Read the caption it writes for you. Change anything you like.
3. Press **Save image**, or **Save or share** on a phone.

Then tap **Within** at the top to see the same photo as colours. You only add a photo once.

Use the original from your camera or phone. Copies from WhatsApp, Instagram and screenshots have usually lost their camera data.

## Exposure: how the photo was taken

Exposure reads the data your camera saved in the file and sets it as a caption under the photo.

| In the caption | What it tells you |
|---|---|
| Logo and model | What took the photo |
| App | Which camera app was used, on phones, if the app signs its photos |
| Lens | Shown for cameras with swappable lenses |
| Focal length | How wide or close the view is. 24 mm is wide, 77 mm is close |
| Aperture | How open the lens was. A low number like f/1.8 blurs the background |
| Shutter | How long it was open. 1/1000 s freezes movement, 1/15 s lets it smear |
| ISO | How sensitive the camera was set. Higher means darker scenes and more grain |
| Compensation, flash | Only appear if they were used |
| Location | The nearest town or city, if the photo has it saved. Hidden until you turn it on |

### Make it yours

- **Edit anything.** Every row is a text box. Type over it, or fill it in by hand for a film scan.
- **Show or hide a row** with the dot beside it. Date, location and a few others start hidden.
- **Get a logo** by typing a brand in the Brand row, even if the photo has no data.
- **Change the frame:** light or dark paper, the photo's own shape or 4:5 for Instagram, and three text sizes.
- **Turn on Colours** to add a strip of the photo's own colours, as in the picture above.

### Take it with you

- **Save image** gives you the photo with its caption.
- **Save all** does every photo you've added, in the same frame.
- **Copy caption** gives you plain text to paste into a post.
- **For a website** gives you a clean copy of the photo and the HTML to put the caption under it.
- **Everything in the file** lists the other details Cam Studio can read, including metering, white balance and serial numbers.

## Within: the colours inside it

![The same photo in Within, with its twelve colours as tall columns named Tuscan Red, Caramel, Olive, Powder Blue and so on](docs/within.jpg)

Within finds the colours in any image and names them after real pigments: Tuscan Red, Powder Blue, Burnt Sienna.

- **Tap a colour** to copy its hex code.
- **Choose how many** you want, from 4 to 16.
- **Save the card** to get a poster with the photo and its palette.
- **Tap the photo** to see it full size.

It looks for colours that differ from each other, so a small yellow flag in a grey street still gets its place. It works on paintings, film stills and screenshots too, since it doesn't need camera data.

## A few things to use it for

- Post a photo with its settings, so people can see how you got it.
- Learn from your own pictures by comparing the ones that worked with the ones that didn't.
- Give a whole series the same frame and caption style.
- Pull a colour palette from a photo for a website, a poster or a room.
- Check whether a photo has your location saved in it before you send it to someone.

## Your privacy

- Photos are opened inside your browser and stay there. There's no server to send them to.
- If a file has your location in it, Cam Studio tells you. It stays out of the caption unless you turn it on, and then it shows the town, not the exact spot. Far from any town, it shows rough coordinates instead. The town is looked up in a list that comes with the page, so your coordinates aren't sent anywhere.
- Saved images carry no hidden data, including location and serial numbers.

## If something looks off

**It says there's no camera data.** The file is probably a copy from a messaging app or an edited export. Try the original, or type the details in.

**The camera app isn't named.** Not every app signs its photos. Type it in the App row.

**My phone shows up as a code, like CPH2581.** Some phones save a code instead of a name, and yours isn't on the list yet. Type the name in, or [open an issue](https://github.com/gundaIf/cam-studio/issues) so it can be added.

**Aperture or lens is missing on a phone photo.** They start hidden. Aperture is fixed on most phones, and the focal length already tells you which camera it was. Tap the dot to show them.

**There's no location.** Many cameras have no GPS, and phones often remove the location when you pick a photo in a browser. On an iPhone, tap **Options** in the photo picker and check that Location is on. You can also type it in the Location row.

**My file won't open.** JPEG, HEIC, PNG and WebP work. Raw files don't yet.

**A tiny colour is missing.** Anything under about 0.1% of the image is skipped as noise. Raising the number of colours helps with the rest.

## For developers

The whole tool is `index.html`, with no build step. Clone it, serve the folder and open it:

```
python3 -m http.server
```

- The phone codes, camera apps, logos and about 130 pigment names are plain lists in that file, so they're easy to add to.
- The one dependency is [heic-to](https://github.com/hoppergee/heic-to) (LGPL-3.0), in `vendor/`. It only loads when a browser can't open HEIC by itself.
- `vendor/places.js` is a list of towns and cities. It only loads when a photo has a location.
- App names come from the EXIF Software tag or XMP CreatorTool. The phone's own camera and photo editors are ignored.

## Credits

Made by [Deen David](https://deeeen.xyz).

The pigment naming was inspired by [Meditations in Color](https://meditationsincolor.com) by Pixel Symphony.

Brand marks come from [Simple Icons](https://simpleicons.org) (CC0), [theSVG](https://thesvg.org) (Canon, MIT) and Wikimedia Commons (Ricoh). They belong to their owners and are used only to say what took a photo.

Town names come from [GeoNames](https://www.geonames.org) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

The pagoda is [a photo by danielbuechele](https://www.flickr.com/photos/danielbuechele/6061409035/), used under [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). Its camera details here are made up for the example.

# Nomai Translator — GitHub Pages starter

A small mobile-first image-recognition website for a ten-clue Outer Wilds-inspired treasure hunt. It uses MindAR image tracking: each printed image is compiled into one `targets.mind` file, and its position in that file selects a matching message in `index.html`.

## What is included

- `index.html` — the translator interface and ten editable sample messages.
- `target-images/` — put your ten final printed target images here.
- `targets.mind` — **you create this file** by compiling your ten images (instructions below).

## 1. Prepare the ten images

Create ten separate, high-quality images (JPG or PNG). For reliable tracking:

- Use detailed images with plenty of distinct edges, shapes and texture.
- Avoid large blank areas, repeated patterns, plain gradients, and tiny details.
- Avoid using ten images that look almost identical.
- Print them matte if possible; glossy glare makes tracking harder.
- Keep the design unchanged between the digital image you compile and the image you print.
- A5 or A6 cards are a sensible starting size.

Save them in `target-images/` with clear names, for example `01.png` through `10.png`.

## 2. Compile all ten images into one target file

1. Open the official MindAR Image Targets Compiler: https://hiukim.github.io/mind-ar-js-doc/tools/compile/
2. Upload all ten images together, in the exact order you want them recognised.
3. Click **Start** and wait for compilation.
4. Inspect the feature-point visualisations. Images with sparse or poorly distributed points may track unreliably; redesign those images if needed.
5. Click **Download** to save `targets.mind`.
6. Put `targets.mind` in the same folder as `index.html` (the repository root).

**Order matters:** first uploaded image is target index `0`, second is `1`, and so on through index `9`. If you change the order or artwork, compile and replace `targets.mind` again.

## 3. Add your messages

Open `index.html` and find `const transmissions = [...]`.

Replace the ten sample titles and texts. Keep the order aligned with the image order:

- `transmissions[0]` = first image uploaded to the compiler
- `transmissions[1]` = second image
- ...
- `transmissions[9]` = tenth image

Keep the array at exactly ten entries unless you also add/remove target entities in the HTML.

## 4. Publish on GitHub Pages

1. Sign in to GitHub and create a **new public repository**, e.g. `nomai-translator`.
2. Upload `index.html` and `targets.mind` to the repository root. You can also upload the `target-images` folder if you want to keep the source images with the project.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. The site address will look like `https://YOUR-USERNAME.github.io/nomai-translator/`.

Camera access requires HTTPS, which GitHub Pages provides. On the phone, open the published address in Safari or Chrome, allow camera access, and tap **ACTIVATE TRANSLATOR**.

## 5. Make a QR code for the website

Once the site is published, create an ordinary QR code containing its GitHub Pages URL. This QR code is just the doorway to the translator; the ten printed Nomai images are recognised separately by the camera after the page opens.

## Testing notes

- Test with the actual printed cards, not only the images on a computer screen.
- Use bright, even light and avoid reflections.
- Keep the full card in the camera view and hold the phone reasonably steady.
- Try the final experience on the exact phone/browser he is likely to use.
- The browser may ask for camera permission the first time.
- This starter loads MindAR and A-Frame from public CDNs, so an internet connection is needed.

## Technical references

- MindAR project and multiple-image examples: https://github.com/hiukim/mind-ar-js
- Official image compilation instructions: https://hiukim.github.io/mind-ar-js-doc/quick-start/compile/
- MindAR multiple-target demo: https://hiukim.github.io/mind-ar-js-doc/examples/multi-tracks

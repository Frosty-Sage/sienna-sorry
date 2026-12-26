# 💌 Letter Bouquet

**A handwritten letter that folds itself into a bouquet, drawn with its own words.**

Made by **Rohit · CodeSmash** ([@codesmash.rohit](https://www.instagram.com/codesmash.rohit/))

<img src="photos.jpg" width="100%" alt="Four photos: the handwritten letter, the paper folding, the bouquet up close, and the back with the handwriting still on it">

<p>
  <img src="preview.webp" width="46%" alt="A handwritten letter lifts its words into the air, rolls into wrapping paper and fills with roses, lilies and tulips">
  <img src="thumbnail.jpg" width="46%" alt="The finished bouquet with roses, a lily, tulips, lavender, berries and a red satin bow">
</p>

▶ [Download the full video](demo.mp4)

## What happens

1. A letter writes itself on paper.
2. Its letters lift off the page and turn gold.
3. The paper rolls up and becomes the wrapping.
4. Flowers grow out of it and open, and a satin bow ties around them.
5. Turn the bouquet around, and you can still read the handwriting on the back.

Look closely: the flowers are drawn with the person's name, the paper with the message, and the bow with the name of the person who wrote it.

## Want one for someone you love?

I make custom ones, as a website or a video, with your own names and message.

**Message me on Instagram: [@codesmash.rohit](https://www.instagram.com/codesmash.rohit/)**

## See it on your computer

Download this folder and double-click `index.html`. There is nothing to install.

- **Drag** to turn the bouquet
- **Scroll or pinch** to look closer
- **Play again** to watch the letter fold again
- **Save picture** to keep an image

It needs a browser with WebGL 2, which every recent Chrome, Edge, Firefox and Safari has.

## How it works

| File | What it does |
|---|---|
| `flowers.js` | Models every petal, leaf, berry, butterfly and the bow as 3D shapes |
| `main.js` | Folds the paper, moves the camera, adds light and shadow, and draws everything with letters |
| `index.html`, `style.css` | The page |

- The paper bends the way real paper does. It rolls into a cone without stretching.
- The picture is split into small cells, and each cell gets one letter. Calm areas spell the words. Edges use the letter whose shape fits best.
- It is plain JavaScript and WebGL 2, with no libraries and no 3D model files.

## About me

I'm **Rohit**, and I run **CodeSmash**. I make love letters, flowers and characters out of code, and turn them into gifts people can open on their phone.

More from me:
- [Rose of 117 languages](https://rohitn22595.github.io/rose-of-117-languages/): a 3D rose made of "I love you"s
- [Dahlia bouquet](https://rohitn22595.github.io/dahlia-bouquet/): seven dahlias drawn with dots and lines
- [Fireworks in code](https://rohitn22595.github.io/fireworks-in-code/): a full-screen firework show

Instagram: [@codesmash.rohit](https://www.instagram.com/codesmash.rohit/)

## Licence

© 2026 Rohit (CodeSmash). You are welcome to open it, read the code and learn from it. Please don't sell it, use it for clients or repost it as your own. For anything else, [message me](https://www.instagram.com/codesmash.rohit/). See [LICENSE](LICENSE).

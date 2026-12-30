# My Wardrobe 💛

A retro outfit builder inspired by the computer closet in *Clueless*, with a blue zebra background, built from **your own clothes**.

## Adding clothes

Drop a photo into the right folder and push or upload it to GitHub. The app picks it up the next time you open it:

```
my-wardrobe/
├── index.html
├── tops/        ← shirts, tees, hoodies, sweaters
└── bottoms/     ← pants, jeans, skirts, shorts
```

Tips:
- **Photograph the item flat on a plain, light background** (or use a product photo). The app cuts away the background automatically.
- **The file name becomes the label.** For example, `black_hoodie.png` shows as **BLACK HOODIE**.
- Tops with *hoodie, sweater, sweatshirt, cardigan, crewneck, fleece, knit, jumper, pullover* or *zip* in the name show up under **SWEATERS**. Everything else shows under **SHIRTS**.
- Bottoms with *skirt* or *shorts* in the name are drawn short. Everything else is drawn as full-length pants.
- Supported formats are `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif` and `.avif`. iPhone `.heic` photos won't load, so export them as JPG first.

## Deploy on GitHub Pages

1. The repository must be **public** (free GitHub Pages needs that, and the app reads your folder list through GitHub's public API).
2. Upload `index.html`, `README.md`, and the `tops` and `bottoms` folders.
3. Go to **Settings → Pages** and set **Source** to *Deploy from a branch*, then choose **main** and **/ (root)**. Click **Save**.
4. Your site is live at `https://YOUR-USERNAME.github.io/my-wardrobe/` after about a minute.

The app finds your repo automatically from the github.io address. If you host it somewhere else, fill in `CONFIG` near the top of the script in `index.html` (`githubUser`, `githubRepo`).

## Notes

- GitHub allows about 60 folder lookups an hour per visitor without signing in. Each visit uses 2, so normal use is fine.
- Your name, photo and last outfit are saved in your browser on that device only.
- Opening `index.html` straight from your computer can't read the folders. Use the GitHub Pages link instead.

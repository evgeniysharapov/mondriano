# History

Piet Mondrian was a [Dutch abstract painter](https://www.theartstory.org/artist/mondrian-piet/). One of his most famous works is:

![Composition with Large Red Plane, Yellow, Black, Gray and Blue](https://www.theartstory.org/images20/works/mondrian_piet_4.jpg "Composition with Large Red Plane, Yellow, Black, Gray and Blue")

Another famous work is [Composition A](https://artsandculture.google.com/asset/NAERSD29ILbwSQ) (1919-1920), in the Galleria Nazionale d'Arte Moderna in Rome.

This project generates images in his style with [ConTeXt](https://wiki.contextgarden.net/Main_Page) and MetaPost.

# Generating Images

Run ConTeXt on the main file:

```shell
context mondriano.tex
```

The result is `mondriano.pdf`. Each run gives a different image, because ConTeXt uses a new random seed every time.

An example of a generated image:

![A generated image](example.png "A generated image")

# Settings

The preamble of `mondriano.tex` sets the page and the image:

```tex
\setuppapersize[A4,landscape]
\setupcolors[state=start]
\setvariables[mondriano][vlines=6,hlines=7,merges=20]
```

- `vlines`: the number of vertical lines.
- `hlines`: the number of horizontal lines.
- `merges`: the number of merge attempts. An attempt that cannot merge does nothing.

The colors come from Mondrian's Composition A:

```tex
\definecolor[mondriano:blue]  [r=.16,g=.19,b=.48]
\definecolor[mondriano:gray]  [r=.64,g=.64,b=.65]
\definecolor[mondriano:red]   [r=.79,g=.19,b=.10]
\definecolor[mondriano:yellow][r=.91,g=.74,b=.06]
```

# How It Works

The MetaPost code in `\startMPpage` does these steps:

1. Put the lines at random positions. Lines stay at least 5% of the page size apart and away from the page edges. The lines divide the page into a grid of cells.
2. Merge cells into regions. Each cell starts as a region of its own. The code picks a random cell and tries to merge its region with the region on the right or above. A merge happens only when the two regions share a full edge, so each region stays a rectangle.
3. Fill each region with a random color: blue, white, gray, red or yellow. Each color has the same chance.
4. Draw the line segments between different regions. Each line has a random width from 4pt to 16pt. Segments inside a region are not drawn, so a merged region shows no line.
5. Draw a black border around the page.

The lines and the gaps must fit on the page. Use at most 19 lines in each direction.

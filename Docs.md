Welcome to the PyxelPalette wiki!
PixelPalette Documentation

Welcome to the PixelPalette documentation! This guide will help you get started with PixelPalette, a Python library designed to simplify the creation and manipulation of pixel art images.
Table of Contents

    [Installation](https://github.com/Yxoro/PyxelPalette/blob/main/docs.md#installation)
    [Getting Started](https://github.com/Yxoro/PyxelPalette/blob/main/docs.md#getting-started)
    [Creating and Manipulating Images](https://github.com/Yxoro/PyxelPalette/blob/main/docs.md#creating-and-manipulating-images)
    [Drawing Shapes](https://github.com/Yxoro/PyxelPalette/blob/main/docs.md#drawing-shapes)
    [Applying Filters and Effects](https://github.com/Yxoro/PyxelPalette/blob/main/docs.md#applying-filters-and-effects)
    [Creating Animations](https://github.com/Yxoro/PyxelPalette/blob/main/docs.md#creating-animations)
    [Contributing](https://github.com/Yxoro/PyxelPalette/blob/main/docs.md#contributing)
    [License](https://github.com/Yxoro/PyxelPalette/blob/main/docs.md#license)

Installation

To install PixelPalette, use the following command:

pip install pixel-palett
from pixel_palette import PixelArt, draw_line, draw_rectangle, draw_circle

# Create a new 100x100 pixel image
art = PixelArt(100, 100)

# Draw a red line
draw_line(art.image, (10, 10), (90, 90), (255, 0, 0), width=2)

# Draw a blue rectangle
draw_rectangle(art.image, (20, 20), (80, 80), outline=(0, 0, 255), fill=(0, 0, 255))

# Draw a green circle
draw_circle(art.image, (50, 50), 30, outline=(0, 255, 0), fill=(0, 255, 0))

# Save the image
art.save('output.png')

from pixel_palette import PixelArt

# Create a new 100x100 pixel image
art = PixelArt(100, 100)
# Save the image
art.save('output.png')

# Load an image
art.load('input.png')

# Draw a single pixel
art.draw_pixel(50, 50, (255, 0, 0))

from pixel_palette import draw_rectangle

# Draw a blue rectangle
draw_rectangle(art.image, (20, 20), (80, 80), outline=(0, 0, 255), fill=(0, 0, 255))

from pixel_palette import draw_circle

# Draw a green circle
draw_circle(art.image, (50, 50), 30, outline=(0, 255, 0), fill=(0, 255, 0))

from pixel_palette import apply_blur

# Apply blur to the image
blurred_image = apply_blur(art.image, radius=2)

from pixel_palette import apply_sepia

# Apply sepia to the image
sepia_image = apply_sepia(art.image)

from pixel_palette import create_animation

# Create a list of frames
frames = [art.image for _ in range(5)]

# Create an animation
create_animation(frames, 'animation.gif', duration=500)
from pixel_palette import create_animation

# Create a list of frames
frames = [art.image for _ in range(5)]

# Create an animation
create_animation(frames, 'animation.gif', duration=500)
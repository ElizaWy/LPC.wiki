# LPC Revised Style Guide
This style guide outlines the standards for creating and modifying pixel art material textures for the Liberated Pixel Cup Revised (LPC Revised) project.

## Overview
The style guide applies to all assets that depict materials such as wood, stone, metal, etc. It is intended to maintain a consistent aesthetic across the project, while allowing artists to retain their unique creative touch.

## Color Palette
The project uses a bright and diverse palette (available in the Palette folder). When designing assets, please stick to this color palette to maintain visual consistency throughout the project.

![Liberated Palette Ramps](https://github.com/ElizaWy/LPC/assets/12552840/6d9d657e-29fe-4b6a-880f-12073a23110a)
![LiberatedPalette - Demo](https://github.com/ElizaWy/LPC/assets/12552840/02288a79-451a-4a98-96de-2bed49dc014e)
![LiberatedPalleteAnalysis](https://github.com/ElizaWy/LPC/assets/12552840/206cd6af-d05a-4b03-95df-d8bd4108eadc)

## Resolution
All assets should use 32-pixel tiles. Larger assets should be divisible by this standard size to ensure compatibility.

## Lighting and Shadows
* **Light Direction:** Lighting should come from the top and slightly to the front and left. This means highlights should be more prominent on the left side and top of objects, while shadows should be more prominent on the right side and bottom.
* **Shadow Color:** Shadows should be colored with a value of **#2a1722**. To achieve the correct darkness, the shadow should have an alpha transparency of 120/256. This will create a consistent, semi-transparent shadow that adds depth without obscuring the underlying details.
* **Shadow Placement:** Shadows should fall on the opposite side of the light source, which is from the front and slightly to the left. The length and angle of the shadow may vary depending on the height and shape of the object.
* **Dark Environments:** In dark environments, such as caverns or at night, shadows may be #000000 (black) to add to the atmosphere of the setting. However, ensure that sufficient lighting is present to maintain clarity and visibility of game objects.

Remember, consistency in lighting and shadow placement is key to maintaining a cohesive look across all game assets. Use these guidelines to ensure that all your art assets have a unified appearance.

## Perspective
LPC and LPC Revised use a top-down orthographic perspective, sometimes called 'three quarter view'. This means that all objects are depicted without perspective foreshortening, maintaining their full size regardless of distance. This gives our project its unique, classic video game aesthetic.

![chest_perspective](https://github.com/ElizaWy/LPC/assets/12552840/ec36444d-7b20-4232-86b7-00245702b2f2)

![60perspective](https://github.com/ElizaWy/LPC/assets/12552840/10c1ccfa-4a6f-4e9e-b6c7-fd0888b048bd)

(Chest and 3d house images are taken from the original LPC style guide, found [here](https://lpc.opengameart.org/static/LPC-Style-Guide/build/styleguide.html).)

## Pixel Ratios
When drawing in this perspective, certain pixel ratios need to be adhered to:
* **Diagonals:** Diagonals should have a 1:2 pixel rise over run. This means for every 1 pixel you move up, you should move 2 pixels across.
* **Squares on the Y and Z axis:** A perfect square on the Y and Z axis will have a 4:3 ratio. This means the width will be 4/3rds the height. For example, the top face of a perfect cube would be 24 pixels high and 32 pixels wide.

## Scale
To maintain consistency, the following scale is used in the LPC Revised project:
* **X axis (horizontal):** 32 pixels is approximately equal to 3 feet or 90 cm.
* **Y and Z axis (vertical and depth):** 24 pixels is also approximately equal to 3 feet or 90 cm.
This keeps the proportions consistent across all assets, and allows for characters and objects to interact with the environment in a visually cohesive manner.

![Scale Guide](https://github.com/ElizaWy/LPC/assets/12552840/4d8e1fc0-70a4-4c6a-a827-0d8b7c9c7b3e)

## Outline
Most assets in the LPC Revised project include a 1-pixel outline. This outline is typically a darker shade of the primary color used in the asset, and it surrounds the outer edge of the object.

![Outline Guide](https://github.com/ElizaWy/LPC/assets/12552840/a0dc7c6d-bc79-4545-a1d2-85cc1f822465)

### Strong Outlines
Strong, solid outlines are used around characters and interactable objects. This helps these objects stand out against the background, making them easily identifiable to players. The outline should maintain a consistent 1-pixel thickness around the entirety of the object.

### Soft Outlines
For props, furniture, and items with softer edges, the outline is lighter around the lit portions of the object. This helps suggest the form of the object and its interaction with light.

When creating a soft outline, choose a color that is darker than the object's fill color but lighter than the standard outline color. Apply this color to the portions of the outline that are being hit by the light source (which, as per our lighting guide, comes from the top and slightly to the front and left).

### Exceptions
There may be some exceptions to these outline rules based on the specific asset and the desired aesthetic. However, in general, these guidelines should be followed to maintain a unified look and feel across the LPC Revised project.

## Material Texture Guidelines
Below are general guidelines for the most common material textures in the LPC Revised project:

### Wood
![Material Guide, Wood](https://github.com/ElizaWy/LPC/assets/12552840/c9cd6eca-696b-4608-95ec-b20452285fe5)
* **Color:** Try to stay to the above ramps.
* **Texture:** Wood texture, if used, should have subtle, horizontal or vertical grain lines. Be careful to avoid making these lines too harsh or contrasted. For a more crisp, clean look, keep the texture to a minimum or none at all.

### Stone
![Material Guide, Stone](https://github.com/ElizaWy/LPC/assets/12552840/080cb9fa-dde0-4bd9-b1fd-2fe39d772a21)
* **Color:** Use a variety of grays, from darker to lighter tones. Implement spots of moss or dirt for natural stones. Use a small amount of uneven brown on the bottom to blend with the terrain.
* **Texture:** Stone textures should feel uneven with some degree of noise. Smooth stone should have a more uniform appearance with slight noise.

### Metal
![Material Guide, Metal](https://github.com/ElizaWy/LPC/assets/12552840/39a195de-7b0b-4a7a-9811-f05038333468)
* **Color:** Whenever possible, try to stick to the above color ramps for your metals!
* **Texture:** Metal should be depicted as smooth unless it's old or weathered. For reflective metals, remember to use high contrast between light and dark.

### Glass
![Material Guide, Glass](https://github.com/ElizaWy/LPC/assets/12552840/cf18b877-38ee-498c-8de3-613987670689)
* **Color:** Glass should generally be depicted with lighter tones and high contrast, when appropriate.
* **Texture:** Glass should be smooth, with 45-degree lines of varying thickness to depict a reflective quality when appropriate.
* **Opacity:** Transparent glass should have an alpha value of 120/256.

### Fabric / Skin
![Skin   Clothes Palette Guide](https://github.com/ElizaWy/LPC/assets/12552840/8030a663-0f92-46b3-bae1-bacb357beb8d)
* **Color:** **Keep to the above ramps!** LPC Revised uses automated scripts to recolor clothing and skin, and any color not in the above ramps will not be recognized.
* **Texture:** Keep to the general silhouette of clothing without appearing too busy. Silk should appear smoother than cotton or wool. Glossy textures should have high contrast.

### Plants / Foliage
![Material Guide, Plants](https://github.com/ElizaWy/LPC/assets/12552840/16c45314-e861-4ecd-adf7-41fead6cad57)
* **Color:** Use varying shades of green from the project's color palette for most plants. Depending on the type of plant or the season depicted, other colors such as reds, yellows, or browns might also be appropriate.
* **Texture:** Texture should reflect the type of plant. For example, tree bark might have a rough, vertical texture, while leaves could have veins. Grass should appear as strands clumped together. Try to imply the texture within the limitations of the pixel resolution.
* **Detail:** For larger plants, such as trees, consider adding details like knots in the trunk or variation in leaf shapes. For smaller plants, details can often be suggested with a few well-placed pixels.
* **Variety:** Try to include a variety of plant life in any natural environment. Different sizes, shapes, and colors of plants can make an environment feel more vibrant and realistic.

***

Remember, these are guidelines, not strict rules. The most important thing is to maintain visual harmony across the project. As long as your assets match the overall aesthetic of the LPC Revised, minor deviations from these guidelines are acceptable.

All displays involve rows and columns of physical screen pixels. Image details (raster or vector) displayed on those pixels either align or do not align with them. Misalignment can result in anti-aliased or blurry results.

We use a pixel grid to design icons. Their size is intended to be fixed. Vector-based icons are designed to look great at a given visual size on the lowest screen density and potentially better at ideally the same size on a higher screen density display. That is the advantage over raster—not that you can change the apparent size at will. Higher screen densities may or may not result in the alignment of image details. When they do not align, it is less perceptible than on lower screen density displays.

If you take a 48 × 48 pixel-optimized icon and shrink it even 1 pixel (or another measurement such as points or inches), you lose clarity. Going bigger has the same problem. The attached image shows the worst-case scenario where the icon has alternating lines of detail optimized for 48 × 48 pixels. At sizes other than 48 × 48 pixels, the result either creates moiré patterns or, at 24 × 24 pixels, results in a gray square.

![image](https://github.com/user-attachments/assets/5987d478-8d28-4ab6-b5eb-ed58c65c9b1d)

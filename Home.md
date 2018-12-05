https://github.com/AceGabrielFigueroa/Pix_Cache_Example

This is one of the examples I created for another project that I oversee. In this project, I made an example use case of the pixel cache in Image Magick. It is implemented through C++ and uses the Image Magick C++ Library. 

This program reads 8 images (Can be .png, .bmp, or .ppm), then layers them together to create a new image. The first 8 images are in monochrome (One channel, one bit). After grabbing the 8 images, I then combined each pixel to create an 8-bit value. This 8 bit value then corresponds to a color table that is user defined/pre-defined. Then we create a new image and place the corresponding color (256 colors) of each pixel (3 Channels, 8 bits each).

Here, I had to think of ways to optimize the algorithm of combining pixels. I had done it through the use of bitshifting, but was not easily readable. I did it this way because it showcases my intent in the project and how it works. Doing it the other way, while easier, does not get my point across to my team members.
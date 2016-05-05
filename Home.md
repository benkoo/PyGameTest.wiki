Welcome to the PyGameTest wiki!

This project is a collection of small programs that demonstrates how to use PyGame, and test its various functions.

### Image Problem
The key issue with PyGame is that when it "successfully" installs, many configuration may not come with extended image support. Therefore, we need to change all images to non-encoded Windows BMP file formats.

So far, I haven't found one website with good enough solution to solve my problem. However, I was able get 
    pygame.image.get_extended() 
to return 1 on my Mac Mini at home.
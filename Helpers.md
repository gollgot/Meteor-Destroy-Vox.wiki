I created an Helpers class in `Meteor-Destroy-Vox/core/src/ch/cpnv/vox/meteor_destroy/Helpers.java` that contains some public static methods and variables we can help us,  I will describe you these things.

## MOBILE_WIDTH and MOBILE_HEIGHT
These two variables are the resolution in pixel of your device. I created these variables because this is more attractive to use the name MOBILE_HEIGHT than Gdx.graphics.getHeight().

## getWidthAdaptToResolution(float widthToChange) and getHeightAdaptToResolution(float heightToChange)
The two methods are very important, because of them **the game works in every resolution of device** lesser than 1440px width x 2560px height. I explain : I created all my images etc. for a 1440 x 2560 screen. And each time I want to display a sprite, or set a margin, etc. I call one of these methods and it will calculate the good with or height for the image, margin etc. with a simple rules of three. 

e.g for a sprite width:

 - The first column is the Standard screen I choose (a big one) 1440px width
 - The second column is my phone screen, 1080px width

| Standard | My screen |
| -------- | ---------:|
| 1440 px  |  1080 px  |
| 500 px   |     ?     |

500 * 1080 / 1440 = 375px 

So for a 500px image in the standard screen I choose, I have to resize it to 375px for my device. So I do that all the time I manipulate width or height, margins etc...

## loadFonts()
Here I loaded all the fonts I will use. I call this method at the launching app because it's a little lengthy.
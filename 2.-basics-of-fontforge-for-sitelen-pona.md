so, you have your glyph svg's ready! Or maybe you don't, maybe you wanna make the glyphs inside fontforge. Either way, let's get into actually **making** the font.
Obviously, first [get fontforge](https://fontforge.org/en-US/downloads/), it's free and it's great! You'll first find a directory list, but since we're starting, click the New button.

You'll be greeted by something like this:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/63421fd0-555d-4db2-9124-3f90658fd694)

A bunch of blank squares which represent each glyph of your font! Before adding the glyphs though, first let's set up some basic info by going to Element > Font Info `Ctrl+Shift+F`:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/5148e799-7d67-4d41-8b2b-1df2ecf77837)

here you can change a bunch of stuff about the font and well for now just go to general:

## sizes

![image](https://github.com/cvni1981/linja-laso/assets/85137836/272cddf8-3bc7-4d84-b92a-d4ccfa2dbc63)

here we'll set the heights for the font, the descender, ascender and em size. In our case:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/96c2af62-e0c0-492c-8d2b-c075f86410e2)

For any *"regular"* font, the ascender height would be how high from the x axis at zero the ascenders go, like the top of the letter `l`. but we're not doing that and this works fine. so set ascender to 1100 and descender to 200, or whatever values you're working with!

Now we can add some glyphs! we'll actually also need at least the small latin letters used in toki pona (`aeijklmnopstuw`), so if you havent made these, make them, come back, select the glyph you wanna add and select File > Import... `Crtl+Shift+I we'll be doing lots of importing so learning the shortcuts is good`.

![image](https://github.com/cvni1981/linja-laso/assets/85137836/8e0b0caf-8639-4e88-8148-3b6a7c65113b)

select the SVG format option in the bottom, type your svg name and...

![image](https://github.com/cvni1981/linja-laso/assets/85137836/4f26eaed-1323-4ffc-b763-47b09120ecde)


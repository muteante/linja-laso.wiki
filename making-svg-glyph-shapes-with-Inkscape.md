ah yes, the first and most fun part of fonting: making the character shapes themselves.
for this i just used what i knew how to use: Inkscape!

the inspiration for this font was this absolutely delightful kijetesantakalu i drew some time in the past:

![20240429_101714(2)](https://github.com/cvni1981/linja-laso/assets/85137836/703bacb7-1929-46cc-97ec-5de53bf3e897)

it's made with just circles and straight lines, within a (almost square) 19x20 grid.
so i thought, why not make a font with this style? with just circles and straight lines and within a grid.

here's a (semi-)helpful tip: start making your font with kijetesantakalu. it's by far the most complex glyph (unless you count lipamanka's which is this plus a star of david and a halo), and it's a good exercise of figuring out how the style of the font will work.

so i went and recreated this in inkscape!

## grids and page size
Go to File > Document Properties... in the top bar; this will open a window but you can drag the tab to the side bar on the right, for easier access later:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/1fce3f28-7df6-4500-829d-ff3e5067f1ed)

you can probably already see the Grids tab, and it has exactly what we need:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/dadae618-466c-4132-b665-0ba77d43e61b)

here you can set the spacing between each grid line, where it aligns to the page, and the colors of the gridlines (the default is a blue that isn't very easy to see so i changed it to white, you can change the default grid in Edit > Preferences > Interface > Grids)

after some fiddling, the kijetesantakalu i made looks like this:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/4591d025-277e-46ea-900a-053a0d46ed20)

instead of that 19x20 grid, this uses a square (you can use whatever bounding rectangle you want) with a 9x9 grid, subdivided into 4 for more precision (sometimes i need to divide it into 8).
i chose 9x9 bc it's close to a power of two (8=2³), but it also has a column that goes through the middle, so i can do horizontal and vertical lines without having to deal with positioning it on 7.5units or something:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/c74e8ced-fa3f-4b76-8820-33963b466736)


having each square of the 9x9 grid be 10mm (this could also be px or pt, the unit doesnt matter when we make it into a font, only the number), the subdivisions are 2,5, meaning a grid like this:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/23f2b68b-0432-44f8-bb7e-3a8313a3af2f)

and i made the 'line thickness' be 1 unit (10mm), so the lines here are much thicker than the original doodle. and that also meant the tail doesnt have any stripes like i usually use in my kijetesantakalu, sad

also, about the size of the page:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/c04b0fe7-218e-41f1-8b82-76e6ec430c1b)

here i gave the box a padding of 1 unit to the sides and 2 vertically, to give space to the cartouches:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/e5148c7a-9901-4b2a-a0aa-a1506c1f26a0)

but you don't need to do this! all you need to do is align the left side of the box with the left margin of the page, you could make it like this: 

![image](https://github.com/cvni1981/linja-laso/assets/85137836/39321db0-3c89-464a-96b8-610e3a6cada1)

but. i didnt know this when making the svgs and i dont really wanna go back and change each and every svg and the font, and i dont really need to, it works either way.

Also, since this (first version of the) font is monospaced, the bounding box is the same for all glyphs. they all use and fit within this 9x9 grid, but can be thinner or smaller if needs be. for example the numbers, which use a 5x9 grid: 

![image](https://github.com/cvni1981/linja-laso/assets/85137836/8777eb57-f2df-4e65-8c6d-f9a837f604dc)

this means there'll be more spacing between the glyphs, because the character width (the bounding box) is still the same, but the glyph is thinner:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/31a1fd39-3f57-4b3d-8ec8-52876b0bed6a)

anyways, here's how i actually made the glyphs:

## making basic shapes
### subtracting shapes

let's begin with ijo: literally just a circle. here's a simple circle made with the circle tool that takes up the whole 9x9 grid:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/a593ea03-8f8c-4095-a81d-571fede94365)

To make the circle actually fit within the grid, turn on the handy snapping by clicking the magnet on the top-right:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/1ae5a4bc-7f53-4373-9bcc-fa57547401e6)

Clicking on the arrow on the right reveals more snapping options:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/9ce277ee-1702-40e4-87e3-bd8e19dc2b6b)

For the snapping to work properly, make sure the Nodes option is enabled.

but we need to give it thickness! how i do it is by putting another smaller circle in the middle, which makes a ring of 10mm (1unit) thickness:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/dbd4772e-b5f0-4102-82e8-a5d4a2ad885d)

i just copy and paste the circle over itself, center it on the same circle and, pressing `Shift+Ctrl`, scale it down by 1u evenly on all sides (dragging with `Shift` scales it on both sides, and with `Ctrl` it keeps it circular instead of oval). and with snapping enabled, it'll also snap right to the grid where we need it.
now we need to subtract the smaller circle from the bigger circle by selecting both the circles (and ensuring the smaller one is on top), and selecting Path > Difference:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/a52df687-89f2-4daa-a0ee-dcc4b62f1a77)

you can also double click to check the nodes that actually make the path:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/9fde2353-c526-4853-aad0-90870183cedf)

you can do this subtraction quicker by just pressing `Ctrl+-` to subtract the shapes.
and there you go! you've made yourself a nice thing. you can also make lipu with this technique, but with rectangles instead.

and you can also use rectangles to slice a circle to make a c:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/e236a8fa-deee-456b-b405-74fba9651b09)

or instead do Path > Intersection or `Ctrl+*` to only keep where the 2 overlap:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/0bd8077e-9349-4611-8fe0-49024f853e38)

and and you can use the pen tool:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/92e66854-5b36-4d9d-8d86-bb41136ee006)
![image](https://github.com/cvni1981/linja-laso/assets/85137836/9491f74d-abae-405f-91c3-244fc840dac6)

To make whatever shape with whatever slopes you need! get silly :p

![image](https://github.com/cvni1981/linja-laso/assets/85137836/92818b82-a737-4257-bdb9-38fdf09e536a)


### adding shapes
now let's do ilo. here's what it looks like:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/54851ef2-e095-478d-a332-a80276599e07)

i just made it with a bunch of rectangles:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/21416f1b-6553-447e-ba73-0f6f09f068dc)

and then i added the shapes by selecting Path > Union or doing `Ctrl++` (in my keyboard layout i have to press `Shift` too to get plus). But, by double clicking and checking the nodes you can see there's a bunch of redundant ones:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/6c3aa1f7-9cd3-4756-97ab-30cabcdf0b72)

since they all just lay on a line, i delete them to make the shape simpler:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/e242f586-3ccb-4a95-8b1f-e6748c634a6f)

Now let's get into diagonals, the nitty-gritty. 

### slanted rectangles that rest on a line
To rotate a shape, when it has the arrows that let you scale it, click it again and the arrows will change to rotation arrows:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/c48e9025-db57-47e7-85c6-90a469842f0b)

The ones on the corners actually rotate the shape, the ones on the sides will shear it, which we dont want. If you rotate it, it'll rotate around the center shown:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/7110f59d-f12d-4074-8147-d1318faff900)

But we can drag it to another place:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/a133fc31-6107-4151-ae15-8af2fc7774f8)

And it'll rotate around it instead! How neat.

![image](https://github.com/cvni1981/linja-laso/assets/85137836/be744793-b4d6-4042-a8e0-ddb9f43ccb21)

But when we drag it, it doesnt snap to the grid like the vertices. For that we click on the arrow next to the snapping magnet and click Advanced Mode:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/ea419ce0-2a4c-4207-896a-efcc337d6728)

Oh yeah, that's the stuff. You can see the Object rotation centers option, so click that. Now when we drag it we can rotate it around a point on the grid, it can even be outside the rectangle:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/36523471-f4b8-486c-b5a0-21585caf3207)

but how will we make the line align with what we need, for example, the slanted line in luka?

![image](https://github.com/cvni1981/linja-laso/assets/85137836/08fc3282-ac01-458d-95b5-9d50610ea99b)

let's say we wanna align the line with this line. I want the rectangle to kinda rest on it:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/4849dd5e-1a69-462c-88a8-ec50f26b6c22)

### <tangent>
I prefer to keep my rectangles and shapes without a border by going to the Fill and Stroke tab > Stroke Paint and selecting the x so it doesn't have a border:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/b9bf8962-2a9e-4336-944c-0b2410f41b8e)

But, for these diagonal helper lines i'd rather. yk. be able to see them. so i give them a bright red color:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/62138beb-6b3d-451c-a67c-a20a87a12d73)

and in the Stroke Style tab, in the unit dropdown, i select Hairline:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/5ba2fee3-daa2-43a5-97ba-092844142d02)

Which makes it have 1px thickness on the screen no matter the zoom. But then, the next shape i draw will also have the border:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/15781239-3363-4de7-9820-ea8b6e516c4c)

so i then go back to the Stroke Paint and remove the border.
...orrr i use this palette at the bottom:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/fe0eea72-a292-442f-9cc2-9239772c2ea8)

you can click the color you want and the shape will have that fill color, or `Shift` click and it'll select the border color. So you can be quicker and `Shift` click the red X which means the red border wont appear. ok tangent over.

i draw the line i wanna align to, then i `Shift+Ctrl` scale it up to give myself some leeway:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/69a36a9b-b360-42f6-969d-8a28c3a59232)

Next i put on a rectangle with a corner on a point where i want the line to be:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/4687f9fd-9bcf-4170-a931-78c54c69dd29)

Now i drag the rotation center to that point:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/f0a15096-4840-49a5-836b-7ba2c3da08e6)

And rotate it until the edge snaps onto the line with the Corner to path text:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/fc23f915-d812-4e54-af50-bed50ea69a40)

(if it doesnt do that, check the advanced snapping settings!)

so it is aligned now! but it's a bit longer than we need. i made the help line and rectangle bigger than they need to be so i dont have to have the exact size to snap wight to the grid point.
So, we double click the rectangle to see the nodes and...

![image](https://github.com/cvni1981/linja-laso/assets/85137836/462c2201-3937-46d2-907b-976cc528d276)

These aren't nodes! this is still a Rectangle object and fontforge does not recognize this, only paths. So go to Path > Object to Path or press `Shift+Ctrl+C` and it's converted to nodes now! Now select the points we need to drag:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/de177127-5be9-4c8a-8932-ad534d5078de)

And drag the point to where we want it to snap and touch the grid:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/1cb3eb43-f647-4900-9fbe-f68906ffeb53)

Combine it with the rest of the glyph with `Ctrl++` and bam! Your hand now has a thumb.
The length of the line, the steepness, where each end of the line is, these you can choose where they are! That's where the designing happens.

But some other cases can be more clampicated.

### slanted rectangles based on a diagonal

For example, the kama glyph: full of slanted lines. 3 of the strokes can be made like how i showed you (with the key points circled in red):

![image](https://github.com/cvni1981/linja-laso/assets/85137836/9f4bad60-3e04-474f-8c1f-412951b6c077)

Fun fact! The feet in my kama and tawa glyphs are symmetrical along the middle vertical line:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/d76e9190-2ecf-4b43-862e-18ab1f20ef07)

So you can duplicate one foot, click this button here at the top to mirror it:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/64b9a8cb-961b-47f1-b9d9-d1cd071852a1)

and align the vertex where we need it!

![image](https://github.com/cvni1981/linja-laso/assets/85137836/2c282d50-a9ad-4f92-a637-9fbf57c1160d)

Here's the kama and tawa glyphs overlaid:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/6d34b32b-813e-419d-8aaf-303718a110e9)

but what about this line? The points we have dont make an edge of the rectangle, they make a diagonal:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/20f7617d-7054-4c1f-b118-7816fdc29397)

Well. clearly i've made the rectangle, so there's a way to do it. The way i figured it out involves a geometric trick: The angle between a circle's tangent and its radius is 90°:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/30847e45-8d81-40cd-8c9d-4e98d60c6ee4)

Perfect for me, because i use rectangles with 90° angles. For this to work you'll need to check the Perpendicular and Tangential lines on the Avanced snapping options:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/e3843781-0037-4856-bdee-9aed910f5945)

So now you can do this!:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/dfebe056-5c78-482b-8050-880bb2d63d61)

And, if you have 2 circles, you can do a line from the center of one circle to tangentially touch the other:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/a7fa0e1b-156a-4a40-a91d-1a9f02374c18)

connecting the 2 lines gives us a rectangle, thanks to that 90° tidbit from earlier!

![image](https://github.com/cvni1981/linja-laso/assets/85137836/112a8aa0-0407-4f2c-9604-da39ad7a87a2)

So, for the kama/anpa glyph, since the final rectangle has a thickness of the circle's radius, we put 2 circles with radius 2u centered on the points we want our rectangle to touch:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/6fa548b9-f04a-465f-97fd-11bc614963fa)

And with the pen tool with straight lines, make a line from the center of one to touch the other tangentially (this can be tricky when its close to a grid point, so zoom in if you need):

![image](https://github.com/cvni1981/linja-laso/assets/85137836/9beae5ff-6cef-43aa-a3ab-38c620024af4)

Then to the center of this circle, then touch the first circle tangentially:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/baeea8fd-7013-479d-914b-e1bd9547d9d1)

And close the rectangle! voilà

![image](https://github.com/cvni1981/linja-laso/assets/85137836/5e28ef7f-ab0f-4c79-b1c9-a8d141f0295d)

Now we can `Ctrl++` add them all up, zoom in real close and check if the vertices are actually where they're supposed to:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/1640ae6c-3f68-444b-bc10-e04fa7527c8c)

and sometimes you can end up with two vertices on the same spot, you can test that if you pull it and another vertex appears from thin air:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/bdcc2464-b594-4649-94d7-889932fe12fa)

So you can select them both and click this merge nodes button:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/d5c4afc8-5ccd-4911-99c9-53fec151f488)

And do some more cleanup if necessary. always do the cleanup

![image](https://github.com/cvni1981/linja-laso/assets/85137836/c648583a-b5d2-4aba-928d-b728ca9b2efa)
![image](https://github.com/cvni1981/linja-laso/assets/85137836/fd35cf35-1179-45a1-9ef6-6901e2662677)

there! phew
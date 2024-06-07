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

### cartouches

now, if you wanna make a tp font, you have to have cartouches. it's how you write names. And like ive said before, theres space above and below for my cartouches. And making the start and ends is also easy, but something you should probably do is make the left ends of your cartouches pointy:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/88f452b2-eb3c-4f0e-a40d-d451ee5d1991)

it's best to not make your cartouches *just exactly long enough* to touch bc that might make a gap. And it's also not good to make too much overlap or else you'll also be able to see it. So make the overlap pointy like this so it blends neatly into the earlier cartouches:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/694a755e-996c-4856-b52a-4c09e56dc73c)

### diagonal lines with horizontal ends (like emitters)

sometimes, lines in my font are slanted, but they're by themselves. and i chop off their ends to make them horizontal, like the emmitters:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/f6d818d8-55d3-4c7e-9c7b-65fdb8db0ea7)

i could just put the vertices at the grid points:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/c3c0be11-c07a-4ab0-ac98-b6bf22c8e56b)

but the line itself gets a bit thinner than 1u. in the suwi glyph, you can really tell:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/34a3480e-2cc7-46cd-947b-858058a084e5)

so what i do is, what i showed: laying the rectangles on a line, with the pivot in a place so that it goes a little bit under where i'll chop it:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/3d31a1f3-66f0-4d14-998e-051b4e140f1b)

add them together and chop them:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/fcda4d5b-3cbd-4dea-b97e-ef4dc49ef4a9)

and then do some cleanup!

![image](https://github.com/cvni1981/linja-laso/assets/85137836/49a0862f-5332-480b-9195-7e7c979b2c1e)

### copy-pasting

oh! and another important thing to know about fontmaking is to copy over or replicate similar shapes between glyphs, to make them more cohesive. in this font i did it by doing the same emmitters:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/3d190a37-d0bc-440a-aec4-03e0c7202436)

the luka shape somewhat:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/c5b2b8db-7547-4c9f-aee9-489a852be9d1)

and the kule prisms:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/25e3495e-5990-49c7-8782-7cb301d21be9)

that was to say: feel free to copy and paste stuff! makes your font look better.
now back to more complicated diagonals.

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

### slanted rectangle tangent to a circle

now with these things under our belt, we can make lines tangent to a circle stroke, so one leads perfectly to another!
Here's my very favorite glyph from this font, the esun glyph:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/dc241d6c-57ff-4a44-b2ff-a0940e2293e9)

Isn't it gorgeous...
Here's the circles and 2 anchor points for the 'legs' of the esun:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/fb3541ae-4d28-4996-bdbe-27a94e23e80e)

we'll make the helper lines touch the circles tangentially:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/437af4f6-cf19-4d4e-9b39-c2af98f99e15)

rest the rectangles on the lines:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/e31ac655-571c-4da7-a20c-e28a918f5ddd)

convert the rectangles to paths and drag the ends where it goes over the tangent to the tangent:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/8aeef796-2cad-40b3-b503-67ce4823e8c0)
![image](https://github.com/cvni1981/linja-laso/assets/85137836/a028a544-4158-4cbb-802d-2a8ccf9b61d7)

but now what about the middle line, the 'spine'? how will we connect 2 tangents to other tangents???

### tangent to 2 circles (esun case)

Here i added 2 other circles midway between the rings:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/f9f859c6-1147-4449-93ab-97c2be231c06)

Effectively, we want something like this:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/8beefd55-a9ac-4a4e-8fdf-3c1d21596d18)

tangent to the 2 middle rings and, therefore, making 90° angles.
To make this, we draw a line between the centers of the circles:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/517fdb2e-f116-4287-b146-ad5c6427591e)

then getting its **midpoint** by just duplicating the line exactly over itself and mirroring it or rotating by 90° (with a button right next to the mirroring one):

![image](https://github.com/cvni1981/linja-laso/assets/85137836/c7c2e4fb-0185-453f-ac8b-fa6a44aea5d9)

as it happens, the center of the line is also the center of the bounding square! also, this is a special case, i'll get to how to do this for any 2 circles later.
Now, from this midpoint you can draw a tangent point to the circle:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/80e9140c-e764-40cc-99b4-e21913759128)

make a triangle, rotate it 180° and bam, we have what we need!!!

![image](https://github.com/cvni1981/linja-laso/assets/85137836/f608cfb8-5541-458f-9c43-a1a2b6aacdbb)

now we can connect where this line intersects the inner circle, make it touch the other external circle tangentially:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/9072554a-c634-4f1d-9172-b9058e04737f)
![image](https://github.com/cvni1981/linja-laso/assets/85137836/bfb5f0d2-11c0-4fb5-a97b-8b1a18b85225)

and we have our delightful little rectangle. so annoying

![image](https://github.com/cvni1981/linja-laso/assets/85137836/e2a08083-cf3d-4bdf-a60d-3c3607e350ee)

### tangent to 2 circles (generalized case)
Here's the example i promised with 2 circles of different sizes and positions:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/3359b4ad-1e78-43ad-88f7-eede3a5c2b70)

(the rings have the same thickness here. you could probably find a way to make it work with different thicknesses, but it's prob very despairful, and i dont need to do it anyways for this font that has equal width on all strokes)

Here's the line connecting their centers:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/91172fc0-b393-4719-870a-b115b9324e8e)

what we want, effectively, is this rectangle

![image](https://github.com/cvni1981/linja-laso/assets/85137836/e6df68a4-8a7d-46e4-ba06-d5796e68576e)

the two triangles here, since their angles are the same, the triangles are similar, so their sides are also proportional:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/e5c33139-6bb0-4422-88a6-75c16986468e)

Where D_total is the tangent we wanna find, divided into bits that are proportional to the radii, at the intersection point between the tangent line and the line connecting the circle centers. from this point we can get a line touching one circle tangentially, then the other like how we did with esun. so how do we get this point?

here i've made 2 rectangles, with one of their sides being the radius of a circle:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/48958bf0-b26e-4f02-a7e5-1ec1ca2ee52b)

so i connect them end to end:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/69a695a2-2cff-40fa-9b90-f406497f0d6a)

select them both so i can move their combined rotation center to the center of a circle:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/d532bba8-b3d8-4180-8d2a-d9fed8787238)

rotate them so they touch the line:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/df71212a-e3e7-4584-ab72-9704721beebf)

and `Shift+Ctrl` scale it until the far corner of the rectangle touches the center of the other circle!

![image](https://github.com/cvni1981/linja-laso/assets/85137836/bca7726f-be43-4cef-91f8-aeb30aa28064)

now, the point we need is where the 2 rectangles meet!

![image](https://github.com/cvni1981/linja-laso/assets/85137836/2de181f4-64f8-4a16-a89c-57c1b7067307)

![image](https://github.com/cvni1981/linja-laso/assets/85137836/c778b23e-76af-429f-bec7-b7e5b3131c85)

and there. phew.

...hey we're still not done with esun!

![image](https://github.com/cvni1981/linja-laso/assets/85137836/e7c4e17c-e2eb-482a-bebf-1f598a25c18b)

i mean you could call this done, but the circles still have a little bit that i wanna get rid of:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/0ece1466-9848-4c5c-a56d-8f5d39a22a4a)

to do that, i grab my pen tool again, and connect these points, again zooming in and making ***sure*** i'm connecting the right points:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/17439ce2-ed1d-4639-a415-f1c5ceae0075)

now all you need to do is subtract the triangle from the ring with `Ctrl+-` and boom!

![image](https://github.com/cvni1981/linja-laso/assets/85137836/10c9f194-71ff-4331-b245-f241398d9a45)

w- wait zoom in

![image](https://github.com/cvni1981/linja-laso/assets/85137836/d5bd4d54-a649-4c92-baf5-7cabe8171b41)

WHAT
...yeah even when the points **are** exactly where they should be, inkscape still. screws it up.
the best one (i) can do is to drag the top one belonging to the circle down to the bottom one, which is where they should be, and merging them together.

![image](https://github.com/cvni1981/linja-laso/assets/85137836/353045f4-97bf-4a28-9f1a-859bc9849832)

![image](https://github.com/cvni1981/linja-laso/assets/85137836/48a7ea3c-e405-414f-97a7-0d9ee70a2af5)

and then the point appears at a completely different place and it doesnt line up. so, drag THAT back to the right place.

![image](https://github.com/cvni1981/linja-laso/assets/85137836/151143bf-5e04-48ed-b5e7-62a364d585db)

and then the shape isnt a circle anymore.

![image](https://github.com/cvni1981/linja-laso/assets/85137836/d726fe6a-d535-4c68-9a8b-7cbf66139ffe)

so add ANOTHER circle and subtract:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/413fa524-bad4-4b08-a347-866e65f7a11c)

this makes a shape with vertices that literally make my skin crawl but. at least it looks like a circle.

![image](https://github.com/cvni1981/linja-laso/assets/85137836/0137f707-a13b-48ed-90be-29be9bb87f58)

now, duplicate it, mirror it vertically and horizontally and place it on the other intersection, `Ctrl++` add them all up, and done!!

![image](https://github.com/cvni1981/linja-laso/assets/85137836/844fa8d8-435f-47b5-9af8-f5e9a6a82fb3)

this glyph has it all: it's janky, it's beautiful, it's a geometry puzzle. i love this glyph

though the only other thing about diagonal lines there is, i. literally forgot how i did the lines in ante fit the bounding box.

![image](https://github.com/cvni1981/linja-laso/assets/85137836/da511651-2804-4055-9e16-6083d8b0bd43)

i probably just fiddled and finagled with it until the software rounded the numbers up so its technically perfect.
if you can figure how to make this legitimately, pls let me know :3

## using spiro paths

so, what about more complex curved shapes? I mean i technically *could* make pilin with only the methods ive shown before, but it'd be ludicrously painful to make.

![image](https://github.com/cvni1981/linja-laso/assets/85137836/c6320e06-b691-425d-ba14-f1cccf1d498b)

so instead i use Spiro paths! To use them, select the ol' pen tool and check this curvy box:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/58b86df7-bdb9-4735-b482-2e72c1b5e753)

now when you draw nodes, inkscape will automatically make a shape that is tangent to all the nodes:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/044db4fb-a7e2-41f5-8432-a57404a6c285)

...although when you first draw it, the first segment is always straight:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/f9e60c80-a0fc-4602-8182-31a81eb4eb06)

but then if you close the curve onto itself, it fixes it:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/347dd5d7-7aa9-43e5-84fb-d97f5f3be82f)

ig thats just inkscape being jank. As you can see, the spiro tool is super useful if you wanna make a circle given 2 opposite points, or making the circle tangent to 3 points!

![image](https://github.com/cvni1981/linja-laso/assets/85137836/935f7522-8d2b-4db6-b401-8e691317b8cd)

or, in this case, to make more complex shapes like pilin. i'd start connecting key points and being symmetrical:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/919dcc05-8302-466d-b3ac-1d6eb63e0d6f)

though all the points are round, so select the pointy ones and click this button to make them corner nodes:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/e5260124-85ed-40e0-84ed-7275295f19a1)

then move their handles so that they are corner nodes:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/6668024e-5b6c-4ebb-8f29-eed8aa611685)

now, you can prob see how this is different from what we've been doing before; we're drawing the general outline of the shape instead of building it with circles and rectangles. to make it look right, go to the shape's Stroke Style and give it the right thickness (for me it was 40px)

![image](https://github.com/cvni1981/linja-laso/assets/85137836/0d187dc7-aa38-4518-ab5a-49b1c89825b2)

and...

![image](https://github.com/cvni1981/linja-laso/assets/85137836/119da6a8-e436-4999-a5e2-da71b062c3b5)

yeah that point looks gross tbh. this is bc the corner angle is too small for inkscape to draw it pointy, or it's not set to make pointy corners. To do that select these options:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/6708b7c4-a1fb-4fad-a6e1-8c5203ab2922)

and make the number here bigger, so that the point can be actually drawn.
so this part takes some finagling until it looks decent (feel free to add more subdivisions to the grid if needed!).
Also making sure the outlines dont overshoot the bounding square (this one does overshoot):

![image](https://github.com/cvni1981/linja-laso/assets/85137836/57c33669-4b91-4f8d-aa46-203a3652f364)

so we have our shape now! And you *could* import this into fontforge, but this point could be better. so for that we convert this shape to a solid path by selecting Path > Stroke to Path (`Ctrl+Alt+C`):

![image](https://github.com/cvni1981/linja-laso/assets/85137836/7971ef57-8a22-494e-b2d6-404a92f7407f)

so now we have plenty more control over the shape and can finagle with the point some more to make it look good:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/308254c6-2445-4bf4-978b-96fa65b95f42)

and voilà! These are all the tools i used to make the main glyphs and cartouches and stuff. but.. what if you want **more**?

## stacking glyphs

so in toki pona, if you wanna save space, you can stack glyphs on top of each other like this:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/c67865a1-06dc-49ea-8a25-07e92abfc8c4)

so, to do this you need to make a new *squished* version of all 120+ glyphs. yeah we're not done
for my font, i decided to make the stacking glyphs 4.25u high, so there's a reasonable gap of .5u between them:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/ff8798c9-7c31-4285-82fe-e9e6011de63a)

so you just have to do it again but now with these constraints. and for me, some glyphs like nasa and musi would look to crap if i compromised them to this height, so i didnt add them (for now at least?). But other than that you can be as creative as ever! But, now that everything is squished, circles can be kinda hard to do without making small. so let's use ellipses!
to make the thickness right, we scale it down by 1u in each direction but only pressing `Shift` so it doesnt just scale evenly:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/81068c3a-2c8c-4378-bf0c-d25b6299ad96)

but, with very extreme ellipses, this can look kinda bad, and the thickness doesnt look so even:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/ce5a7498-7bff-457a-8868-2f5b980ccd5a)

so for that we have another tool under our sleeves:

### ellipses with dynamic offset

So, duplicate the ellipse so we have 2 identical ellipses on top of each other. select one of them and click Path > Dynamic Offset (`Ctrl+J`)!
Now when you double click to edit, you'll only see one node:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/a3336997-2a32-499c-a092-f10fec519ec4)

and if you drag that node you'll get exactly what we need, equal thickness! that's what dynamic offset does to any shape for that matter.

![image](https://github.com/cvni1981/linja-laso/assets/85137836/a68c2c90-87da-4e22-a7f3-f475d9dd1356)

though, as you can see it can make some pointy vertices, especially with high offsets:

![image](https://github.com/cvni1981/linja-laso/assets/85137836/aeac9ffb-5f1b-465e-831b-b1c1c553f4c4)

and also, if you zoom in, if you just snap the offset node to a grid point, the shape will overshoot the grid a bit! 

![image](https://github.com/cvni1981/linja-laso/assets/85137836/8bc706cf-b01d-4d1b-b22c-76623da8a659)

So you need to change the offset just a bit to make it just the right thickness.

![image](https://github.com/cvni1981/linja-laso/assets/85137836/5d8d7827-16d5-431b-8d0c-f770868addeb)

To do:
- add scaled glyphs when i get to them in the font
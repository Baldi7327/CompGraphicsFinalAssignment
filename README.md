# CompGraphicsFinalAssignment

I forgot to Show it in the video but some of the effects can be toggled 
by clicking L

Youtube Link: https://youtu.be/aKIg166pVss 

Texture Site Link: https://www.freepik.com/free-vector/abstract-hologram-gradient-background_4350032.htm#fromView=search&page=1&position=0&uuid=a5a45224-409a-41d9-9166-6130b70254fe&query=hologram 

I am aware that the build shows the textures as an error as a result of the tag being changed in the new urp.

I did not submit Assignment 1 and as such cant make any statments
regarding improvements, however I feel the design chocies I made gave 
some life to the little bit of information that was present in my small scene.
They added roughness, detail, and some movement as well as other eye 
catching factors to the scene.

Now to begin the explanations for my implimentations and the reasons 
they help improve the scene.

Toon Shader
The origional had  base colour, ramp texture, and rim lighting, this was then modified to add
a base map, adding a texture as opposed to just colour. UV scrolling was added to make the base mpa 
texture scroll over time. A normal map was added, providing the benefits of a normal map 
(per pixel lighting detail) on top of the toon shader effects (ramp texture). The shadows cast onto the too shader can now 
coloured seperatly from the rest of the shader. An emmision colour was then added to enable to use of unities built in bloom system. 

Hologram Shader
Origionally had a main texture, rim lighting, and horizontal scan lines. It was then modified to add a tint, allowing you to more easily colour correct it.
Emmision was also added in a manner simialr to that of the toon shader, making it look much more like a true sci-fi hollogram than before. The noise based flickering/glitching was added
in the form of an additional texture that scrolles in a non linear manner (x,y axis) making it appear more random. Distance fading was also added, making the texture fade in an out based 
on camera distance (interpolates the transparency of the entire object by distance). Height based dissolve allows for manually adjustable fading in and out based on variables from ground
up whereas the previous one works based on camera distance.

Rim Lighting Shader
Origionally it was simply a base colour, and a rim colour, and it calculated the view direction to determine the rim effect relative to the camera. This has been modified to instead of a 
base colour, use a base map, allowing for use of a texture as a base, with the base colour now colouring the texture. Interaction witht he main scene light were added, making it illuminate 
the rim lighting effect instead of simply putting it on top of the object (it receieves shadows etc from the scene light). Width float and intesity float were added to adjust the rim width 
and its intensity, this is done seperatly from the rim power itself. The pulsing was also added along with pulse speed and amplitude to alter the rim factor and intesity to make it look like pulse. 
Emmision was also added to make it look more vibrant.

Water Shader
Origionally this shader was actually two different shades we covereed in class, the scrolling water and waves shaders, which I then combined into one shader to have both affects active on one 
game object. I did this to create a more detialed water like effect allowing for both flowing waves and the look of moving water simultaneously. 


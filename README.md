# Intro to CG Final Exam Practical

## Assets Used
Bamboo 001 C | ambientCG
https://ambientcg.com/view?id=Bamboo001C

## Water Shader

The first requirement was a water shader. From the provided screenshot, the water shader in the old game looks like simple tiling texture. We can do better than that! I started with the water shader provided in the lecture notes.
<img width="2880" height="1704" alt="Water1" src="https://github.com/user-attachments/assets/7786f0b6-b91c-4b26-83c0-b94f55f61084" />
<img width="2880" height="1704" alt="Water2" src="https://github.com/user-attachments/assets/db75c5de-28f4-4ae8-9536-d4f93ea57c3b" />

Now this "kinda" looks like water, but there are a few things I think that could be improved. For one, it basically just looks like a flat texture. To fix this, I maxed out the Metallic and Smoothness values.
<img width="2880" height="1704" alt="Water4" src="https://github.com/user-attachments/assets/58222d84-e3c8-4731-a6b4-0335123a5cf7" />

I also removed the texture variable and just plugged BaseColor directly in to simplify it, since I'm not planning on using a texture for this prototype.
<img width="2880" height="1704" alt="Water4" src="https://github.com/user-attachments/assets/9b18b762-7a47-485e-9c25-7d0e07b399a3" />

Here is what it looks like now:
<img width="2880" height="1704" alt="Water5" src="https://github.com/user-attachments/assets/25499f77-e2b4-4b5a-8756-f419c1718747" />

Another problem is that the waves only generate on the x axis. I added another branch to generate waves on the y axis and added them into one vector.
<img width="2880" height="1704" alt="Water6" src="https://github.com/user-attachments/assets/e85eafc6-e128-4a44-8d07-8e8d1d7081dc" />

Final shader graph:
<img width="2880" height="1704" alt="Water8" src="https://github.com/user-attachments/assets/cc5026c5-3381-4af3-90e2-1b679a4e1714" />

Final effect:
<img width="2880" height="1704" alt="Water7" src="https://github.com/user-attachments/assets/54751e35-7cd4-49c0-9ac2-685baba37ee2" />

## Hologram Shader

The next requirement was a hologram shader. I decided to add it to the fireballs. These fireballs look like slow-moving projectiles, but slow moving projectiles don't exactly scream "danger" the way a fireball should. By using a hologram shader and applying scanlines in the opposite direction the fireballs are moving, I can make them appear faster without actually increasing the game's difficulty. I also want to add an emission effect so the fireballs glow like real fire.

To start, I used the base shader graph for holograms provided with only a few changes. I removed the texture as usual, and also removed the unused rim strength parameter.
<img width="2880" height="1704" alt="Hologram1" src="https://github.com/user-attachments/assets/531fced9-ce28-42d0-8d90-c690d7cc44a6" />

Rendering both sides of the sphere's faces was giving me trouble, so I changed it to render just the front face.
<img width="2880" height="1704" alt="Hologram2" src="https://github.com/user-attachments/assets/cb18087b-ae3d-449f-bb2a-91471956fa90" />

Here's what it looks like now:
<img width="2880" height="1704" alt="Hologram3" src="https://github.com/user-attachments/assets/f483cd55-6605-4cc1-8e22-47b95e74a354" />

As I said earlier, I wanted an emission effect. I did it the simplest way I knew how:
<img width="2880" height="1704" alt="Hologram4" src="https://github.com/user-attachments/assets/78a20498-0d3c-4a7b-af49-159562be8888" />

Final graph:
<img width="2880" height="1704" alt="Hologram6" src="https://github.com/user-attachments/assets/f14782d3-f398-4c17-91b3-db626fa61407" />

Final effect:
<img width="2880" height="1704" alt="Hologram5" src="https://github.com/user-attachments/assets/956bcb05-c6b8-48e4-b8ea-ad0099cccbc4" />

## Normal Mapping (Second Half of Course)

The bridge looks like the developers couldn't manage to get the amount of detail they wanted on this old hardware. Let's add some detail to the bridge. A good way to do this without complex geometry would be a normal-mapped texture!

I did this in a pretty simple way with a lit shader.
<img width="2880" height="1704" alt="Normal1" src="https://github.com/user-attachments/assets/5a9c2035-12c4-468f-be8f-f0b5027b73a4" />

Here's what it looked like:
<img width="2880" height="1704" alt="Normal2" src="https://github.com/user-attachments/assets/c46b8e0e-dee4-40ac-baef-b63ae197263b" />

Problem: the logs are too big! To fix this, I added a UV scaling branch in the graph.
<img width="2880" height="1704" alt="Normal3" src="https://github.com/user-attachments/assets/0827e373-fb86-4a4d-ba77-64fa63b1561b" />

Also, the logs weren't really the right color. So added another branch to tint the texture.
<img width="2880" height="1704" alt="Normal4" src="https://github.com/user-attachments/assets/4ed20c8e-cbe8-42a9-afa5-f56dc2b84d34" />

Final graph:
<img width="2880" height="1704" alt="Normal7" src="https://github.com/user-attachments/assets/c7ad8bf2-dd55-4850-88e0-b65673b11dc3" />

Final effect:
<img width="2880" height="1704" alt="Normal5" src="https://github.com/user-attachments/assets/773593b6-1631-40ac-8792-ba39edfc689e" />

Here's a screenshot in which I changed the angle of the direction light so you can see the effect of the normal map:
<img width="2880" height="1704" alt="Normal6" src="https://github.com/user-attachments/assets/d1b0dca0-ef89-4220-9338-c55ce41e7f22" />

## Color (First Half of Course)

At this point I was running out of time. This is *technically* a shader from the first half of the course! Behold.

Final graph:
<img width="2880" height="1704" alt="Color1" src="https://github.com/user-attachments/assets/8d361d53-207a-4e4c-825d-ac3a8f65e7d8" />

Final effect + final scene setup!
<img width="2880" height="1704" alt="Color2" src="https://github.com/user-attachments/assets/96bf797a-db48-4907-af74-b5060b4f2624" />

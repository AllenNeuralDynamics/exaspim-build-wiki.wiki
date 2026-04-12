This section will walk through how to build the detection path hardware, including the linear guides, stage, objective and camera.

# Installing Linear Guides
The objective is designed in a way that allows it to image through ~35mm of water, but the exact distance from the imaging chamber needs to be fine-tuned. Imaging through liquid media with a different refractive indices would require the objective to be moved further or closer to the chamber. The linear guides are sturdy enough to allow the heavy camera and objective to move back and forth smoothly when pushed by a small stage from the back. 

## Mounting and preparing the clamp and support blocks
The support block supports and straightens the back edge of the linear guide, and the clamp block supports the opposite side and allows the pressure on the linear guide bearings to be adjusted with set screws.
1. Place the support block in the cutout section of the baseplate to the left (if looking from the front of the microscope)
2. Using *M5x22mm SHCS*, fasten the support block to the baseplate until the screw caps are **snug but not tight (until just barely touch the surface of the blocks)**
3. Then, with two people - one person should push the support block as hard as they can into the lateral edge of the baseplate cutout while the second person tightens all of the screws, starting in the middle of the support block and working to the edges.
4. Next place the clamp block in the opposite baseplate cutout.
5. Repeat the process from steps 2 and 3 with the clamp block
6. Also thread in the M5x12mm flat tip set screws halfway into all of the horizontal holes on the clamp block with the tips facing the inside
<img width="1642" height="460" alt="image" src="https://github.com/user-attachments/assets/ecc3f8a3-aea2-4702-9e69-8f979ec24099" />


## Cleaning and mounting linear guides
1. The linear guides come with a large amount of shipping oil in the bag that needs to be cleaned off thoroughly, especially in the bearings. You can wipe them off as much as possible and then rinse with ~100% isopropanol until all oil is gone
2. Put some grease along all of the edges of the linear guides that will be flush with other metal to prevent rusting
![bd1ef6aa-6767-4ec7-bb4f-d9feab7340eb](https://github.com/user-attachments/assets/b55badf0-b2a6-4ac2-8668-650f36d28580)
3. While wearing gloves, mount one side of the each roller guide to the two sides of the camera mounting plate using *M5x16mm SHCS* with the V-grove facing outwards. 
4. Tighten the screws until they are barely snug, and then using two people - one person should press hard on the roller guide into the camera mounting plate while the other person tightens the screws all the way.
![764ca1b9-803c-46ca-a6ce-9ca58351062f](https://github.com/user-attachments/assets/01f1c99a-4bbc-48c6-bd62-f7577048f8ce)
5. Apply grease liberally to the v-groove of all the roller guides and assemble them together so the roller cage and bearings are in the middle of both sets. Slide them back and fourth and make sure grease gets to every edge of the guides
![a2b45053-1722-4634-a710-969139157e6d](https://github.com/user-attachments/assets/d0527a0c-b66c-4e34-a2ab-4809e438532e)
![556f8b83-9908-419a-bb43-3bc69ab90a19](https://github.com/user-attachments/assets/61a49248-7bdb-495b-8021-60d7a0ec8b5d)
![4cf832ec-3aed-4936-a19f-06d481ee94b1](https://github.com/user-attachments/assets/42dc95a0-39a3-464a-b03f-de8da295579f)
6. While holding the guides together, lower them into the space between the blocks
![3fe7cf83-dbcf-4374-a6df-2e362b0f839c](https://github.com/user-attachments/assets/1b7bd0a9-a561-48a9-937e-d4646912a33c)
7. Firmly push the outer roller guide against the support block, and screw it tightly to the baseplate with *M5x16mm SHCS*
8. For the roller guide close to the clamp block, screw it until it is just barely snug with the baseplate
9. Then tighten the set screws in the clamp block using a torque screwdriver until the set screws are all at (*need specific torque)
10. Tighten the SHCS M5x16mm screws
<img width="1662" height="450" alt="{13D16F1A-0E2C-4E27-9D9B-B5BECE900423}" src="https://github.com/user-attachments/assets/b7a0827f-6171-4594-8309-b9a8364e4e31" />


## Camera Stage
1. Mount both camera stage mounting blocks using *M6x16mm SHCS*. The left-side block with the locating pins should be tightened to the baseplate all the way, but the other block should be left loose.
2. Place the *ASI LS-50-AMCRL:1 stage* between the two mounting blocks and push it firmly against the mounting block that has the locating pins before tightening the horizontal *M6x16mm SHCS* screws to mount the stage to both blocks. Follow this by tightening the vertical screws in the right-side mounting block all the way.
3. Next, mount the aluminum connecting rod to both the camera mounting plate and the stage using *M6x12mm flat head screws*. The small spacer should be placed between the rod and the stage. (This connecting rod has thin sections that allow some bending of the rod in case the travel direction of the stage and the linear guides is slightly misaligned).

<img width="1566" height="475" alt="{7D65F295-E6BC-4355-89E0-FF9A28DE4D22}" src="https://github.com/user-attachments/assets/348d209f-9493-45fe-b838-039b6c8c54a8" />

4. Now, with two people, take the camera and objective assembly and carefully place it onto the camera mounting plate with objective facing the front of the microscope. Fasten it to the camera mounting plate with *M5x12mm SHCS*.

<img width="1809" height="460" alt="{095DE7FB-08D8-413C-9835-D19E75A0E5DA}" src="https://github.com/user-attachments/assets/b90fd2b7-f102-4d53-aa10-798cbbedd1bf" />

### Vibration Control Camera fan
The prototype ExA-SPIM had too much vibration from the fan being attached directly to the camera, so this version has a rubber pipe bellow separating the camera from a lower-vibration fan.
1. Start by unmounting the stock fan and unplugging its cable from the camera
![cef9aee0-b086-4cd9-a45e-2b897358de78](https://github.com/user-attachments/assets/3ba70d8b-0d23-423b-9445-54685a46dee1)

2. Next, plug in the *Noctua NF-A6x25 FLX fan* to the camera using the *low noise adapter* that comes with the fan.
![7953a7bf-4d73-4d6a-87e0-80e35159c7ba](https://github.com/user-attachments/assets/006f22b9-981a-4673-8135-32c99b2d68d8)

3. Stretch one end of the *SM2B45 rubber bellow* around the *3D printed fan adapter* and the other around the *3D printed camera adapter* such that the square sides of the two adapters are aligned to each-other. This can be made easier by running the bellow under hot water first.
4. Mount the *camera adapter* side of the bellow to the camera, and then mount the *fan adapter* to the fan. Add the fan guard from the stock fan to the back of the new fan while mounting the fan to the adapter.
5. To assemble the components that hold the fan, start by fastening the *1/2" post holder* to the *fan mount adapter* using a *1/4-20 set screw*, and then mounting the *fan mount adapter* to the ASI stage using *M6x12mm flat head screws*.
6. Attach a *1/2" post* to the bottom of the *fan adapter* with a *1/4-20 set screw", and then secure the post inside the *1/2" post holder*.
<img width="953" height="650" alt="{BA6299F0-5EF7-439B-AC9D-304B742DD28F}" src="https://github.com/user-attachments/assets/061f147b-d499-4ac6-a09c-2ead57f14e85" />




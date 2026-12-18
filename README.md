# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
1. Launch Autodesk Fusion 360, open a fresh design document, and set the workspace unit preference to millimeters (mm).

### Derive:
2. Start a new sketch on the XY plane and construct the base mounting plate profile, defining all key boundary dimensions and marking the exact locations for the pivot pin holes.

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.


3. Extrude the sketch profile to create the solid base plate body, then convert it into an independent component and save the file.


## PROCEDURE:
### 1. Launch Autodesk Fusion 360, open a fresh design document, and set the workspace unit preference to millimeters (mm).


### STEP 2: Importing the components.
2. Start a new sketch on the XY plane and construct the base mounting plate profile, defining all key boundary dimensions and marking the exact locations for the pivot pin holes.


### STEP 3: 
3. Extrude the sketch profile to create the solid base plate body, then convert it into an independent component and save the file.


### STEP 4: Aligning the components
Then we align the imported, Gear linkage model, in its respective slot of the base.
For aligning the component onto the base, we use the align option, available in Modify>Align.
For aligning the component onto the base, we first select the “from” coordinates then we select the “To” coordinates in the given base model. At first, the model might not align properly, so, we use the flip option to bring the component to the desired position.

### STEP 5: 
We follow the same steps for aligning the components onto their respective      slots on the base component.


### 5. Create a new sketch to outline the inner parallel connecting links, ensuring accurate center-to-center hole spacing, then extrude the geometry to thickness.


### Note: 
If the components do not fit properly into the slots, it can be moved into the slot using the Move option.

## INPUT: 

#### LINKAGE


8. Open a new assembly design workspace and insert all component parts—the base plate, two spur gears, two inner links, and two gripper jaws

![image](https://user-images.githubusercontent.com/113594316/199413513-8fa5b9db-0546-49d0-ad4c-230b22984d3c.png)

#### BASE PLATE  

9. Ground the base mounting plate in place or apply a rigid joint relative to the origin so it remains fixed as the reference frame.


![image](https://user-images.githubusercontent.com/113594316/199413545-3b2fd515-6e27-4d28-9da3-c9ce20cb2a42.png)

#### GEAR LINKAGE

10. Create Revolute joints between the central holes of the two spur gears and their respective pivot posts on the base plate.


![image](https://user-images.githubusercontent.com/113594316/199413566-05708531-fc78-44c9-ab98-4f8a9066d318.png)

#### FINGER

11. Manually adjust the rotational alignment of one gear slightly so that its gear teeth cleanly mesh into the gear gaps of the opposite gear without body overlap.


![image](https://user-images.githubusercontent.com/113594316/199413594-5de9578e-5800-4e69-8c76-6a5749e31805.png)

#### ASSEMBLED VIEW

12. Establish a Motion Link between both gear revolute joints using a -1 ratio, compelling them to rotate in opposite directions at matching angular velocities.


![image](https://user-images.githubusercontent.com/113594316/199413636-df0a61ce-964f-490d-9a16-e5986ebbf403.png)


13 . Enable Contact Sets or drag one of the gears around its axis to test the full range of motion, confirming that the gripper jaws open and close synchronously.


14. Save the final assembly file, then create a new 2D Engineering Drawing document to generate orthographic projection views and exploded views for technical documentation.



## OUTPUT:
<img width="1005" height="701" alt="Screenshot 2026-12-02 140950" src="https://github.com/user-attachments/assets/3588963c-e206-487e-94ed-eafea9aeac04" />

<img width="532" height="292" alt="WhatsApp Image 2026-12-06 at 7 16 48 PM (1)" src="https://github.com/user-attachments/assets/7049e894-425e-493a-8b04-83a5f07c91a9" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done

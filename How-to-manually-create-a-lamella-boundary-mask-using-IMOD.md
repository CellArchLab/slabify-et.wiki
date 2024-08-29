1. Open your tomogram in `3dmod` (from IMOD):
```bash
3dmod tomogram.mrc
```
It should open the ZaP window first:

![image](https://github.com/user-attachments/assets/962291df-7761-426b-a92e-9c45497142f4)

2. Make sure that 3dmod is in **Model** mode:

![image](https://github.com/user-attachments/assets/1a8162bf-9538-4b69-a4cf-26f281177a53)

3. Open the **Slicer** window either by clicking the menu **Image → Slicer** or by pressing the \ key:

**Tip:** Make sure to click the "high resolution" interpolation button (the checkerboard)!

![image](https://github.com/user-attachments/assets/14159449-70b7-4378-a14b-7ad3b21faae5)

We will be using these slider controls in particular:

![image](https://github.com/user-attachments/assets/6d97096c-5dfd-4d28-a6a1-1a15fd3eeead)

4. Now change the **X rotation** slider (the first one) all the way to the left (-90 degrees):

**Tip:** If your tomo is very noisy, you can increase the number of averaged slices via the **Img** button

![image](https://github.com/user-attachments/assets/44ac3ce9-26ea-4eb1-8a6e-abb50ae4cf90)

5. Now change the **View axis position slider** (the last one) almost all the way to the left, i.e. somewhere the edges of the lamella are still clearly visible (the exact position does not matter):

![image](https://github.com/user-attachments/assets/6566ec53-b056-47f6-9e53-aaf2a2e362ca)

6. You will now click **4 points** defining the lamella boundary using the **middle mouse button**, in this order:

**top left → top right → bottom left → bottom right**

_This order is very important!_ The points should form the letter Z in green.

You don't have to click exactly the "top left" corner of the lamella (say), just approximate positions are fine. See the example:

![image](https://github.com/user-attachments/assets/2d196cb2-5559-4fa6-970d-a38d328cf2ec)

7. Now change the **View axis position** slider somewhere in the **middle** and repeat this process, always respecting the order of the points: **top left → top right → bottom left → bottom right**

![image](https://github.com/user-attachments/assets/35ece435-af68-4ada-92a0-73aae2aa21c6)


8. Finally, change the **View axis position** slider almost all the way to the **right** and click the 4 points one last time, again in the same order:

![image](https://github.com/user-attachments/assets/0d1663a0-6473-4030-93f5-a5f55294375f)

9. Now go back to the 3dmod main window and save your model: **File → Save Model As...**

**IMPORTANT: you can call your model whatever you like, but please use the .mod extension!** In this example, we will call it `tomogram_boundary.mod`.

![image](https://github.com/user-attachments/assets/2f31f91d-bc0b-4684-a2e8-02e24841d3cd)

10. Now, using the Linux command line, go to where your model was saved and run the following IMOD command to convert your model to a plain text file containing the X,Y,Z coordinates of the twelve points:

**Tip:** this step is optional since Slabify can read `.mod` files directly

```bash
model2point tomogram_boundary.mod tomogram_boundary.txt
```

The contents of the `.txt` file should look something like this:
```
       38.67      968.00      388.00
     1013.33      968.00      334.67
       32.00      968.00      248.00
     1012.00      968.00      209.33
        4.00      488.00      324.00
     1014.67      488.00      305.33
        4.00      488.00      202.67
     1014.67      488.00      174.67
        8.00       89.00      260.00
      994.67       89.00      272.00
        4.00       89.00      142.67
      969.33       89.00      152.00
```

11. Now you can use Slabify to create a boundary mask by fitting two planes through the points that you've clicked:

```bash
slabify --input tomogram.mrc --output tomogram_slab_mask.mrc --points tomogram_boundary.txt

```

12. Finally, you should visualize the slab mask and certify that it matches your tomogram:
```bash
3dmod tomogram.mrc tomogram_slab_mask.mrc
```

![image](https://github.com/user-attachments/assets/76798934-921b-4370-a4a5-f9079e241c28)



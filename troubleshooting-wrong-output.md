**General notes:**

- positions of the 293 Sequential LEDs are read from 32x32 vertically (they correspond to a circle).

- Distances and angles are measured w.r.t. centre of images

- image is formed at Object plane at at angle with the optical axis (vector dd makes an angle theta_h with optical axis!)

**Checks done:**

```diff
+ 1. check input parameters in test_setup() to be same as txt file with data, they match! (done!)
+ 2. display img in for loop over images (after sorting), checked m=128, looks same as input (done!)
+ 3. change Bkg threshold to what was commented out, nothing changed (done!)
+ 4. uncomment start L100 in main.m , nothing changed(done!)
+ 5. change input to "Tian14_ResTarget", error is still huge ~1e7 and stops after 6 iterations
+ 6. change input to "Tian15_inVitroHeLa", error is still huge ~2e7 and did not converge after 10 iterations
+ 7. test different processing ROI: Np = 344 (top figure); 
+ 7a-  increasing it, e.g. to 2048(bottom figure), increases the cropping size, shown is stained dog stomach I(:,:,128). 
+ 7b-  nstart = [100,100] defines the coordinates to do the cropping.
```
**default**

<img width="754" alt="Screenshot 2022-05-05 at 14 24 02" src="https://user-images.githubusercontent.com/44359186/166922271-05898469-7c7c-4c96-af40-11bda9a8380c.png">

- This looks like the default output in **Fourier** domain, despite it is actually a real image!!!

**increased**

<img width="754" alt="Screenshot 2022-05-05 at 14 22 57" src="https://user-images.githubusercontent.com/44359186/166922053-000a5799-5068-45af-a325-471c41e319fa.png">

- error is still huge!

# 8. LED indices:

starting at L111: % reorder LED indices based on illumination NA
for ex: for stained stomach samples, original_index==128 becomes new_index==5 after reordering!

```diff
+ the order of LED is sorted according to the NA where it is shown at the FD in the right fig for the 293 LEDs
+ the left fig shows the 32x32 LED arrays
```

<img width="1124" alt="Screenshot 2022-05-09 at 15 18 11" src="https://user-images.githubusercontent.com/44359186/167594168-6fa53848-bbd5-49bd-8b96-acaea19c61cb.png">

```diff
+ 9. Keep track of changes to one image (index==128):

+ 9a- after crop/patch (the 344x344), image is just cropped and index is the same!

+ 9b- after reordering according to NA, index is changed however image is still the same (the cropped one from previous step)

+ 9c- after BKG subtraction (called denoising), i.e. the Ithresh_reorder, index and image are the same as previous step

+ 9d- the image given as input to the AlterMin function looks as expected!

+ 10. tested opts.poscalibrate ='sa';'ge'; it takes really long time even for the 1st iteration and gives lots of warnings -> need more investigation.

+ 11. Checking huge error
+ 11a- Error is defined as: `err2 = err2+sqrt(sum(sum((I_mea-I_est).^2)));`

+, where I_mea = Ithresh_reorder

+ , I_est = sum(abs(psi0).^2,3)

+ 11b- When checking I_mea, there are huge values, e.g. 6.42e+03 at (1079,1480) and neighbours which the I_est can not well predict due to their high offset!
+ 11c- Therefore error is confirmed to come from the measured data (not the estimated!) and for the moment it is not important to fix.

+ 12- Fourier/real options look as if they are reversed!

+ 12a- actually these options are only for potting O in a correct way; meaning if 'real' then just plot the field, however, if 'fourier' then apply inverse Fourier transform and then plot, that's it. 

```

# Issues

```diff
- not resolved yet
! WIP
********************
- units in FD
- Image dim are reversed! In L.84 of USAF_Parameter.m, ncent = [1080,1280]; this is flipped w.r.t. the input data 2560x2160. However they are also flipped in L.47 of main.m, so whole thing is consistently flipped, I guess/hope
! many quantities (in USAF_Parameter.m: e.g. FoV, m, etc) use Np which is a single integer while the image size is not symmetric. The single k-vector is to keep the output patch image size not too large.
```
 
# WIP

# Extending Np to be 2D
- At first attempt to fix Np, reconstructed O looks fine but P (a complex double) has many large values of intensities. When using imshow(abs(P)) it looks like a pupil which is slightly darker from the left side. 
- The fnc GDUpdate_Multiplication_rank1() updates it, need to check its input/output of O and P to narrow down the reason for such behaviour.
- At second attempt, reconstructed high resolution O look good as well as the P! (validating results ongoing)

1. check input parameters in test_setup() to be same as txt file with data, they match! (done!)
2. display img in for loop over images (after sorting), checked m=128, looks same as input (done!)
3. change Bkg threshold to what was commented out, nothing changed (done!)
4. uncomment start L100 in main.m , nothing changed(done!)
5. define processing ROI: Np = 344; increasing it to (1024 (bottom) or 2048(top)) increase brightness & gives a structure to I(:,:,128) (done!)
<img width="522" alt="Screenshot 2022-05-04 at 16 02 28" src="https://user-images.githubusercontent.com/44359186/166697952-781deb46-7d06-4c5f-abe9-78d0b626fcca.png">
<img width="522" alt="Screenshot 2022-05-04 at 16 05 23" src="https://user-images.githubusercontent.com/44359186/166698517-b13563f2-aab6-4e3c-bb45-f3683ba10457.png">

6. change input to "Tian14_ResTarget", error is still huge ~1e7 and stops after 6 iterations
7. change input to "Tian15_inVitroHeLa", error is still huge ~2e7 and did not converge after 10 iterations

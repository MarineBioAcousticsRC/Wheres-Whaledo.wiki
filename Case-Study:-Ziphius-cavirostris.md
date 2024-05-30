The _Where's Whaledo_ repository includes a goose-beaked whale case study with one example encounter for learning how to use the software. The following steps will guide you through how to use this software to generate 3D tracks using our practice encounter or on your own data.

If using our practice data, skip to step 4.

### 1. Instrument orientations
Calculate instrument positions, hydrophone orientations, and sound speeds. If you're using our practice data, these are already calculated for you and can be found in the practice data folder. To learn how these were calculated, or to calculate them yourself for your own data, visit [[ here | Calculate Hydrophone Positions]]. 

<img width="908" alt="Screenshot 2024-05-29 at 3 25 39 PM" src="https://github.com/MarineBioAcousticsRC/wheres-whaledo/assets/81193849/2d7c83cd-6124-4de8-973e-ae147c970d00">

<br>
<br>

### 2. Find whale encounters
_Ziphius cavirostris_ encounters were located in our dataset using a machine learning workflow ([Frasier et al 2017](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005823), [Frasier et al 2021](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1009613), [Triton software](https://github.com/MarineBioAcousticsRC/Triton), [DetEdit software](https://github.com/MarineBioAcousticsRC/DetEdit)). Learn more about this process by reading the [Where's Whaledo publication](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011456).

<br>

### 3. Run detector
Run the detector to calculate azimuth and elevation values for each echolocation click using the detect_clicks_4ch function. 
You can use the script run_detector_per_array.m in the detection folder. This will output a DET file that contains information about the direction of arrival and time of each click. For more information on this step, including equations, see the [Where's Whaledo publication](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011456).

<img width="917" alt="Screenshot 2024-05-29 at 3 51 14 PM" src="https://github.com/MarineBioAcousticsRC/wheres-whaledo/assets/81193849/b1951550-9435-4a97-a997-aab7f5306549">

<br>
<br>

### 4. Run brushDOA interface
Run the brushDOA interface to visualize detections on each array in azimuth-elevation space. Use the Analyze_detections.m script in the DOA_small_aperture folder.

<img width="912" alt="Screenshot 2024-05-29 at 4 17 32 PM" src="https://github.com/MarineBioAcousticsRC/wheres-whaledo/assets/81193849/b512f791-683e-481d-902d-8a59534c8823">

<br>
<br>

This interface is used to remove signals not produced by goose-beaked whales. Individual whales are labeled and associated between arrays. For a more detailed description of how the interface works, visit [[ here | Using the brushDOA Interface]].

![journal pcbi 1011456 g003](https://github.com/MarineBioAcousticsRC/wheres-whaledo/assets/81193849/fe0ffc26-a19b-41e8-be1c-4b06b1315fc9)

Figure from the [Where's Whaledo publication](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011456).

<br>

### 5. DOA intersect
Intersect DOA points to get 3D whale positions using the det_to_3d_loc_DOA.m script in the DOA_small_aperture folder. Input the H matrices for each 4-channel array, found in the practice_data folder.
<img width="912" alt="Screenshot 2024-05-29 at 4 17 32 PM" src="https://github.com/MarineBioAcousticsRC/wheres-whaledo/assets/81193849/b512f791-683e-481d-902d-8a59534c8823">

You will generate first a struct and figure with the 3D positions of each click detected on both arrays. Next, you will generate a 3D figure with a smoothing spline fit through the 3D points.

![3Dfigs](https://github.com/MarineBioAcousticsRC/wheres-whaledo/assets/81193849/acb3b842-c854-4e6e-bc56-36400134b8a8)

Localized points (left) and spline fit to those points (right).
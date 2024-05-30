The brushDOA interface allows you to remove detections not produced by your target species, label individual whales, and associate whales between arrays.

### 1. Explore the interface
The top three figures are from the first 4-channel array, and the bottom three figures are from the second. Azimuth and elevation angles are plotted vs time, and azimuth and elevation are plotted against each other. Each point is a detection.

![rawDOA](https://github.com/MarineBioAcousticsRC/wheres-whaledo/assets/81193849/bcb5ff42-0e9d-407c-851f-cdc7e4235a43)

### 2. Familiarize with keystrokes
When you run the brushDOA interface, there are several keystroke commands with which to familiarize yourself.
* 0 - remove a label. By default, all detections are initially labeled as 0.
* 1-8 - label a whale with a number one through 8. Assign different individuals to different numbers.
* d - delete. Delete a detection that was not produced by a whale from the interface.
* z - zoom ON. Enter zoom mode. From here, you can draw a bounding box with your cursor around the section that you would like to zoom in on.
* x - zoom OFF. Exit zoom mode.
* r - reset zoom. Return to the default zoom setting. Must use this keystroke command after you've entered zoom mode.
* a - associate. Once you've labeled whales on one array, find those same whales on the second array.
* u - undo. Undo the most recent keystroke command only.

### 3. Remove non-whale signals

It is clear visually which detections are from the target species and which are not. These superfluous detections are from various sources like echosounders, ADCPs, and environmental noise.
![rawDOA_labeled](https://github.com/MarineBioAcousticsRC/wheres-whaledo/assets/81193849/a18a9a4b-7c4b-4879-a4ab-0c7928da43c6)

Once you've identified these signals, remove them by brushing over them and deleting them (use the 'd' keystroke command).
<img width="1512" alt="Screenshot 2024-05-29 at 5 21 40 PM" src="https://github.com/MarineBioAcousticsRC/wheres-whaledo/assets/81193849/51c54ed8-8a61-4f44-8848-095e19e28bb9">


### 4. Label individual whales

Once removing detections not produced by whales, start assigning labels to individuals. Since there are more detections on the second array (bottom three plots), it makes sense to label these plots first.
<img width="1511" alt="Screenshot 2024-05-29 at 5 27 44 PM" src="https://github.com/MarineBioAcousticsRC/wheres-whaledo/assets/81193849/750cfc28-f5cb-4258-9f05-1c58d6ca0aa7">

There are two individual whales, labeled in color:
<img width="1510" alt="Screenshot 2024-05-29 at 5 29 56 PM" src="https://github.com/MarineBioAcousticsRC/wheres-whaledo/assets/81193849/3700e9b0-97c4-4314-8569-30fc99e36dd6">

### 5. Associate whales

Match whale labels on the second array to the detections on the first using inter-click intervals. For more information on how this works, see the [Where's Whaledo publication](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011456). Use the 'a' keystroke command.

<img width="1510" alt="Screenshot 2024-05-29 at 5 36 24 PM" src="https://github.com/MarineBioAcousticsRC/wheres-whaledo/assets/81193849/809a97f2-d4b5-403f-a32c-27c4c79b742b">

After association:

<img width="1508" alt="Screenshot 2024-05-29 at 5 38 04 PM" src="https://github.com/MarineBioAcousticsRC/wheres-whaledo/assets/81193849/9268223a-c797-4677-9853-634241ca2fc5">


Although there are two whales present, only one whale was recorded on both arrays (labeled here in red). This is the only whale that we will be able to calculate 3D locations for.


### 6. Final brushing

After association, finish brushing detections on all arrays. Make sure that each detection has received a label! Save the cleaned encounter.

<img width="1511" alt="Screenshot 2024-05-29 at 5 40 00 PM" src="https://github.com/MarineBioAcousticsRC/wheres-whaledo/assets/81193849/a561262d-0d1f-4b0b-adfd-206c2ec2666d">



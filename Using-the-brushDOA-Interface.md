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

### 4. Label individual whales

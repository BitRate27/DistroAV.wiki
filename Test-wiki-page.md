## Outputting NDI from OBS
### Goal
Create a NDI stream from OBS which can be found and displayed by an NDI receiver on a network
### Requirements
* 2 PCs (PC1 and PC2)
* 1GB Ethernet Connection between PCs
* [OBS installed](https://obsproject.com/) on PC1
* [DistroAV installed](https://github.com/DistroAV/DistroAV/wiki/1.-Installation) on PC1 
* [NDI Tools installed](https://ndi.video/tools/) on PC2
### Outcome expected
View output of OBS running on PC1 in a NDI Viewer on PC2
### Steps
1. Open up OBS on PC1
2. On menu for OBS, under Tools, select "DistroAV NDI® Settings"
<img width="242" alt="Screen Shot 2024-12-11 at 7 54 20 AM" src="https://github.com/user-attachments/assets/f58e7aea-4e82-432a-aa98-7e143c42bc62" />

3. In Settings, click on Main Output
<img width="579" alt="Screen Shot 2024-12-11 at 7 55 17 AM" src="https://github.com/user-attachments/assets/33142187-1448-408a-879e-b271a02f77f5" />

4. Select OK -> _Main/Program is now sending NDI on the network_
5. On PC2, open up the NDI Video Monitor (macOS) or NDI Studio Monitor (Windows)
6. On the menu for NDI Video Monitor, select NDI
7. Select PC1
8. Select OBS
<img width="471" alt="Screen Shot 2024-12-11 at 8 13 12 AM" src="https://github.com/user-attachments/assets/de057303-2537-4352-bbf1-52064add2937" />

## Result
### PC1
<img width="700" alt="PC1" src="https://github.com/user-attachments/assets/084c67d1-9e27-439a-96cf-2bd1d02d3230" />

### PC2
<img width="700" alt="PC2" src="https://github.com/user-attachments/assets/d5338586-c505-4f67-b428-38e7b323cec7" />
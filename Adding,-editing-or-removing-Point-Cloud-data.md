The data has to be converted using [Potree Converter](https://github.com/potree/PotreeConverter/releases).  
The files that Potree Converter accepts are XYZ, LAS, LAZ, PTX or PLY.  
You can manager Point Cloud data by using the button Manage Point Cloud Files or by doing it manually.

# File Manager
* Compress the converted data folder content into a zip.  
* Use the Point Cloud Manager in the main web application.
* Click the green cross to add a new Point Cloud Data
* Select the zip file.  
* Input the desired name.
* Select the image file for the preview. 

# Manually
* Include a preview.png inside the converted data (where cloud.js file is).  
* Copy the converted data inside the asherat666-peruse-a-rue/public/lg-potree/resources/pointclouds/[NAME] folder.  

The manager and the library will automatically detect the changes when the page is refreshed.


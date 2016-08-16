#Point Cloud Importing
The data has to be converted using [Potree Converter](https://github.com/potree/PotreeConverter/releases).  
The files that Potree Converter accepts are XYZ, LAS, LAZ, PTX or PLY. Take into account that they must be readable and, thus, the files must be in ASCII format, not in binary.

##How to transform other types into acceptable ones
If you need to transform any other type of data into the accepted ones by Potree Converter, there are many applications that let you do so:
* [3D Studio Max](http://usa.autodesk.com/3ds-max)
* [AutoCAD](http://usa.autodesk.com/autocad)
* [MeshLab](http://meshlab.sourceforge.net)
* [Blender](http://www.blender.org)
* [ParaView](http://www.paraview.org)
* [Maya](http://usa.autodesk.com/maya)

Despite of this, it is HIGHLY recommended not to import 3D models, as this project focus on using Point Cloud data.
The 3D models have less information to be represented and, therefore, the Point Cloud transformed data will have unfilled parts.

#Point Cloud Management
You can manage point cloud data by using the Point Cloud Manager or by doing it manually.  
The manager and the library will automatically detect the changes the next time that the page is refreshed.  

## Point Cloud Manager
### Add
* Compress the converted data folder content into a zip. (Only the content!).   
* Use the Point Cloud Manager in the main web application.
 * Click the green cross to add a new Point Cloud Data
  * Select the zip file.  
  * Input the desired name.
  * Select the image file for the preview. 
  * Click on Add

### Edit
* Click on the edit button below the point cloud preview image
 * Specify the new name
 * Select a new image file

### Delete
* Click on the delete button below the point cloud preview image
 * A confirmation window will popup

## Manually
### Add
* Include a preview.png inside the converted data (where cloud.js file is)
* Copy the converted data inside the asherat666-peruse-a-rue/public/lg-potree/resources/pointclouds/[NAME] folder

### Edit
* To edit the point cloud data name, change asherat666-peruse-a-rue/public/lg-potree/resources/pointclouds/[NAME]  folder's name
* To edit the image, change the preview.png inside the previous mentioned folder with the desired new .png image

### Delete
* Directly delete the asherat666-peruse-a-rue/public/lg-potree/resources/pointclouds/[NAME] folder


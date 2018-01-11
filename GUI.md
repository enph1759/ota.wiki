# GUI
### Overview
The goal of the GUI is to provide the user full access to the features of the software tool in a setting that is abstracted from the source code. The GUI consists of two pages, the Main page and the Torsion Measurement page.

### Page Descriptions
#### Main Page
In the Main page, the user is able to select the video they want to analyze using the **Set Video Path** button and able to preview the video using the **Preview Video** button. At this point the user can also set the file path to the folder they would like the results saved to. Once the user decides which frames they would like to calculate eye rotation for, they can set the start and end frame numbers in the entry fields. Before being able to calculate torsion, the user must construct a pupil list. After doing so the **Measure Torsion** button is activated and the user can enter the Torsion Measurement page. It is important to note that a save path must be set before performing a measurement to have the results saved to the correct location.

#### Torsion Measurement Page
In the Measurement page, the user is able to configure torsion measurement options. Required parameters are shown under the Measurement Options heading. Here the user is able to first choose between interpolation and up-sampling. Interpolation sets the transform resolution to one degree and interpolates torsion results at the resolution entered in the **Resolution** entry field. Up-sampling sets the resolution of the transform to the resolution in the **Resolution** entry field. Next, the user can decide whether to quantify torsion using the full iris or a subset of the iris by checking **Full Iris** or **Subset Iris** respectively. If **Full Iris** is selected, options to set the segment and window bounds and to select features are deactivated. The noise replacement option can only be set if **Full Iris** is selected, and activates the manual noise replacement options. Once parameters are set the user is able to measure torsion using the **Run** button. After completion, two animations, a saving option and a plotting function are available.


### GUI Element Summary

A detailed summary of the buttons/entry fields displayed from top to bottom in the Main menu and their associated tasks are given in the following list:
 
* **Set Video Path** - Button    
Opens a file explorer dialogue box, in which the user can navigate to, and select the video they wish to analyze. 
    
* **Preview Video** - Button    
Opens a new window in which the user can scroll through each frame using the arrow keys. Left/right keys increment the frame number by 50 and up/down keys increment the frame number by 1.
    
* **Set Results Save Path** - Button    
Opens a file explorer dialogue box, in which the user can navigate to, and select the folder in which they wish results to be saved to.
    
* **Start Frame Number** - Entry Field    
The value entered is used to define the starting frame number of the set of frames that torsion is measured for. The number is also the index of the reference frame, against which rotation is measured.
    
* **End Frame Number** - Entry Field    
The value entered is used to define the last frame number of the set of frames that torsion is measured for.
    
* **Construct Pupil List** - Button    
Constructs a list of pupil objects for video frames in between the start and end frame number, inclusively.
    
* **Preview Pupil Locations** - Button    
Opens a new window in which the user can scroll through each video frame, with the pupil location overlayed if it exits. Left/right keys increment the frame number by 50 and up/down keys increment the frame number by 1.
    
* **Measure Torsion** - Button    
Opens up the Torsion Measurement page. Only active once a pupil list has been constructed.


A summary of the buttons/entry fields displayed from top to bottom in the Torsion Measurement menu and their associated tasks is given in the following list. The options in the **Measurement Options** section are required parameters. Depending on the configuration chosen, the options in the **Measurement Settings** are activated or deactivated.

* **Back to Main Menu** - Button    
Returns to the main menu.
    
* **Interpolate** - Check Box    
If checked, correlation is performed on iris sections that are transformed using a resolution of 1 degree, and the result is interpolated at the resolution entered in the Resolution entry field. Using this option allows faster run time, and comparable accuracy to up-sampling methods and is recommended as the standard option. Interpolating and up-sampling are mutually exclusive, therefore selecting one automatically deselects the other.
    
* **Upsample** - Check Box    
If checked, correlation is performed on iris sections that are transformed using the resolution entered in the Resolution entry field. Using this option slows algorithm run-time if resolution is set to below 1 degree. Using this option is recommended as a secondary check to interpolated results. Interpolating and up-sampling are mutually exclusive, therefore selecting one automatically deselects the other.
    
* **Full Iris** - Check Box    
If checked, correlation is performed on the entire iris. The reference frame used in this case is an extended version of the iris in the first frame. This option is recommended if the subject in the video has a large portion of their iris exposed, with minimal occlusion from eyelid/eyelashes. Results using this method are expected to be more accurate as a greater amount of information is used during the correlation stage. However, using the full iris is more sensitive to noise as it is more likely that eyelids and eyelashes interfere with results. Checking this box disables entry fields associated with the subset method including the Iris Segment Bounds, Iris Window Bounds entry fields and the Select Feature button. Full iris and Subset iris options are mutually exclusive, therefore selecting one automatically deselects the other. Selecting this option is also compatible with noise replacement methods.
    
* **Subset Iris** - Check Box    
If checked, correlation is performed on a subset of the iris. In this case, the reference frame is defined by the Radial Thickness entry field and Iris Window Bounds entry field. Similarly the comparison frame is defined by the Radial Thickness entry field and the Iris Segment Bounds entry field. The subset iris method is recommended if the user encounters a subject that has a large portion of their iris occluded by eyelashes or eyelids. Full iris and Subset iris options are mutually exclusive, therefore selecting one automatically deselects the other. Selecting this option is not compatible with noise replacement methods.
    
* **Noise Replacement** - Check Box    
If checked, user can replace occluded sections of the reference frame with noise. Can only be set if full iris method is used.
    
* **Radial Thickness** - Entry Field    
Used to define the radial thickness, in pixels, used in the polar transform. This value is required regardless of the options used.
    
* **Resolution** - Entry Field    
Used to define the transform resolution if up-sampling method is used, and interpolation resolution if interpolation method is used. This value is required regardless of the options used.
    
* **Select Upper Occlusion Limit** - Button    
Opens a new window in which the user is prompted to select the point on the reference iris that defines the angle beyond or before the vertical axis in which there is no iris coverage by eyelashes or eyelids. The absolute value of the angle difference between the vertical axis and the coordinates of the click are stored. Portions of the iris transformed within $90^\circ** \pm$ the computed difference are replaced with noise. After selecting this point **Record Upper Occlusion Limit** must be selected, after which the status will update to set. Only active if noise replacement is used.
    
* **Select Lower Occlusion Limit** - Button    
Opens a new window in which the user is prompted to select the point on the reference iris that defines the angle beyond or before the vertical axis in which there is no iris coverage by eyelashes or eyelids. The absolute value of the angle difference between the vertical axis and the coordinates of the click are stored. Portions of the iris transformed within $270^\circ** \pm$ the computed difference are replaced with noise. After selecting this point **Record Lower Occlusion Limit** must be selected, after which the status will update to set. Only active if noise replacement is used.
    
* **Iris Segment Bounds** - Entry Field    
Used to define the angle bounds above/below the selected iris feature of the comparison iris. The value entered in this field is added to, and subtracted from the feature angle and is then used as input to the iris transform function. Only active if subset method is chosen.
    
* **Iris Window Bounds** - Entry Field    
Used to define the angle bounds above/below the selected iris feature of the reference iris. The value entered in this field is added to, and subtracted from the feature angle, and used as input to the iris transform function. Only active if subset method is chosen.
    
* **Select Feature** - Button    
Opens a new window in which the user is prompted to select an iris feature to track. After selecting the feature **Record Coordinates** must be selected, which stores the result and increments the number of features to track. Only active if the subset method is used. The application is written to sequentially repeat the analysis for each selected feature, and store the result in a list. When plotting or saving each series is differentiated by feature number.
    
* **Clear Clicked Values** - Button    
Deletes all stored feature coordinates in the feature location list.
    
* **Run** - Button    
Runs the algorithm using the settings configured in the application. If the subset method is chosen, multiple runs occur for each stored set of feature coordinates. If the full iris method is chosen, only a single run occurs. It is possible to compare full and subset methods by configuring the settings to first use the full iris, or subset iris methods and pressing run. Then re configuring the settings for the method not used in the first analysis case, and pressing run again. Each time the run button is pressed, torsion results are saved to a list, that is only reset when the application is closed and re-launched.
    
* **Animate Axis Rotation** - Button    
Opens a new window in which the user can scroll through frames that include an overlay of the pupil, as well as a set of axis that rotate according to the torsion computed for that specific frame. Left/right keys increment the frame number by 50 and up/down keys increment the frame number by 1. This animation is valid for both the full and subset methods.
    
* **Animate Window Location** - Button    
Opens a new window in which the user can scroll through frames that include an overlay of the pupil, as well as a wedge that shows the reference frame location determined in each frame. The wedge rotates according to the torsion computed for that specific frame. Left/right keys increment the frame number by 50 and up/down keys increment the frame number by 1. This animation is only valid for the subset method.
    
* **Plot Results** - Button    
Opens an interactive plot, generated by Plotly in a browser window, that shows all the torsion series measured during the session. Each series is differentiated in a legend that summarizes the options used to generate the series as well as the feature number, if applicable. In this window the user is free to customize the plot using Plotly tools, or save it to their local machine.

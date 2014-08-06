##Opening a file

Files containing a seismic trace can be opened with **File > Open...** or **File > Open Recent** in case of recently opened files. 

After selecting a file, a dialog window is displayed to select data format and sampling frequency.

[[http://jemromerol.github.io/media/load-dialog.png|align=center|alt=load dialog]]


The datatype selection dialog consists of two parts: 

* **Options:** Allows to choose file format (text or binary), and sampling frequency. If binary format is selected, allows to select datatype (16, 32 or 64 bits, PCM or floating point) and endianness of data (little-endian or big-endian). 

* **Data Preview:** Displays a preview of the seismogram values as will be loaded depending on the datatype selected in **Options**. 

Some of the data characteristics can be automatically identified by APASVO, such as whether the file is binary or text, the endianness or the sampling frequency in text files when it is added as a comment in the first line of the file. 

>**Note:**
 
>If selected format settings do not let to read the content of the signal correctly, **Data Preview** shows  instead a message indicating that the contents of the file are not readable `(*** There was a problem reading the file content ***)` and the dialog disables the OK button to prevent data loading with those options. 





## Exploring the signal

To explore the signal you can use the signal minimap tool, which is displayed below the main view of the signal: 

[[http://jemromerol.github.io/media/minimap.png|align=center|alt=minimap]]

If you can not see the minimap, make sure to have it activated from **View > Signal Minimap**. 

The shaded section of the minimap represents the portion of the signal visible in the main view. You can drag the shaded section to move along the signal, or click directly on the portion you want to be displayed. 

You can also interact with the main view to explore the signal by using the tools in the navigation toolbar: 

[[http://jemromerol.github.io/media/nav-toolbar.png|align=center|alt=nav toolbar]]

* To drag or zoom the signal click on the **Pan/Zoom** tool  ([[http://jemromerol.github.io/media/move.png|alt=panning tool]]). Once selected, the mouse cursor will become a hand when moved over the main view of the signal. Clicking and dragging with the left mouse button you can move the signal in the desired direction. Clicking and dragging with the right button increases or decreases the zoom in the desired direction. 

* To zoom in/out on a specific part of the seismogram use the **Zoom to Rectangle** tool ([[http://jemromerol.github.io/media/zoom_to_rect.png|alt=zoom to rect]]). Once selected, the mouse cursor will become a cross when moved over the main view of the signal. When clicking and dragging with the left mouse button a rectangle is drawn indicating the area to be zoomed-in after the mouse button is released. Using the same method with the right mouse button zooms out in the selected area. 

* To navigate through the views that you have visited (eg. If you want to return to previous view after zooming or scrolling the signal) use the **Reset Original View** ([[http://jemromerol.github.io/media/home.png|align=center|alt=home]]), **Back to Previous View** ([[http://jemromerol.github.io/media/back.png|align=center|alt=back]]) and **Forward to Next View** ([[http://jemromerol.github.io/media/forward.png|align=center|alt=forward]]) tools. 

If you can not see the navigation bar, make sure to have it activated from **View > Toolbars > Navigation Toolbar**. 





##Signal visualization

From **View > Signal** you can choose which data visualizations you want to show/hide: signal amplitude, signal envelope, spectrogram and characteristic function. 

You can change various spectrogram settings from **Edit > Settings... > Spectrogram**. The spectrogram settings dialog allows to select the kind of window used (Hann, Hamming, Blackman...), as well as its size and the overlap between windows.

[[http://jemromerol.github.io/media/specgram-settings.png|align=center|alt=Specgram settings]]
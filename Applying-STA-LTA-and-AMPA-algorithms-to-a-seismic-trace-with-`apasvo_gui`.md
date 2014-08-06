You can use STA-LTA and AMPA algorithms by clicking on the **Apply STA-LTA** ([[http://jemromerol.github.io/media/stalta.png|align=center|alt=stalta tool]]) and **Apply AMPA** ([[http://jemromerol.github.io/media/ampa.png|align=center|alt=ampa tool]]) tools from the analysis toolbar: 

[[http://jemromerol.github.io/media/analysis-toolbar.png|align=center|alt=analysis toolbar]]

If you can not see the analysis bar, make sure to have it activated from **View > Toolbars > Analysis Toolbar**. 

You can also apply the algorithms by using **Analysis > STA-LTA...** and **Analysis > AMPA...**





##Applying STA-LTA

After selecting the STA-LTA algorithm, a dialog window is displayed allowing to select the settings of the method.

[[http://jemromerol.github.io/media/stalta-settings.png|align=center|alt=stalta settings]]

The STA-LTA settings dialog consists of two parts: 

* **STA-LTA:** Allows to select the length of the STA and LTA windows (in seconds). 

* **Takanami Settings:** Let you choose whether to apply Takanami's algorithm on an interval centered at the onset time estimated by the STA-LTA algorithm. If you choose to apply Takanami's algorithm to the results, the dialogue allows you to select the radius of the interval in which it will be applied (Takanami Max. Margin). 




##Applying AMPA

After selecting the AMPA algorithm, a dialog window is displayed allowing to select the settings of the method.

[[http://jemromerol.github.io/media/ampa-settings.png|align=center|alt=ampa settings]]

The dialog consists of several parts: 

* **General Settings:** By default, the AMPA algorithm implemented by APASVO is applied to a seismic trace using overlapping windows. The general settings allow you to choose the size of the sliding window and the step used in each successive application. Noise threshold percentile can also be chosen. 

* **Filter Bank Settings:** Allow to set the filter bank used in the AMPA's multi-band processing stage. 

* **Filter Lengths:** A list of filter lengths (in seconds) used by AMPA at the enhancement filter stage. The length of a filter is related to the duration of the detected events. An enhancement filter for long duration events can negate short duration events and vice versa. You can use  ([[http://jemromerol.github.io/media/list-add.png|align=center|alt=list add]]) and ([[http://jemromerol.github.io/media/list-remove.png|align=center|alt=list remove]]) buttons to add/delete filters to the list. Double-clicking on a filter allows to edit its value. 

* **Takanami Settings:** Let you choose whether to apply Takanami's algorithm on an interval centered at the onset time estimated by the AMPA algorithm. If you choose to apply Takanami's algorithm to the results, the dialogue allows you to select the radius of the interval in which it will be applied (Takanami Max. Margin). 




##Displaying the results

After applying the picking algorith, the caracteristic function is displayed in the main view of the signal and the list of estimated onsets are shown in the list of events. Each estimated event is indicated by a vertical marker in the main view and in the minimap.


[[http://jemromerol.github.io/media/analysis-results.png|align=center|alt=analysis results]]


##Editing events using the Event List 

The event list shows estimated onset times in a tabular format: 

[[http://jemromerol.github.io/media/event-list.png|align=center|alt=event list]]

Each entry of the table contains a number of fields with information of a registered onset. Some of the fields can be edited by double clicking them:

* **Name:** Name assigned to the event. Editable. 

* **Time:** Arrival time of seismic phase. Not editable. 

* **Cf Value:** Value of the characteristic function at time indicated by **Time**. Not editable. 

* **Mode:** Possible values are _automatic_ if the onset time has been obtained as a result of the execution of a picking algorithm, or _manual_ if it has been manually modified. Not editable. 

* **Method:** If the event has been manually edited the value of this field will be _other_. Otherwise the value will refer to the algorithm used to get the onset time: _STALTA_, _AMPA_, _Takanami_, _STALTA + Takanami_, _AMPA + Takanami_. Not editable. 

* **Status:** Indicates the current status of event confirmation. Possible values ​​are _reported_, _revised_, _confirmed_, _rejected_ and _undefined_. Editable. 

* **Comments:** You can add additional comments on the event. Editable. 

The events of the table are colored using as criterion one of the user selectable fields. The color code can be configured using **Edit > Settings... > Colors**. 

[[http://jemromerol.github.io/media/color-settings.png|align=center|alt=color settings]]

To delete an event right-click on it and select **Delete Selected Event(s)**, or select it and then use **Edit > Delete Selected Event(s)**. To delete multiple events simultaneously repeat the same process by selecting multiple events at once with **Ctrl+left click** or **Shift+left click**. You can also delete all events with **Edit > Clear Event List**. 





##Editing an event from the main view of the signal 

To select an event from the main view of the signal left click on it. 

You can manually edit an onset time by left clicking on its marker and dragging it to the desired position. 

You can apply Takanami's algorithm directly in an interval centered on an onset time by right-clicking on its marker and selecting **Apply Takanami to Event**. 





##Manually adding a new event 

To manually create a new event select the portion of the signal where you want to add the event by clicking and dragging on the main view of the signal. Right click on the selected signal portion and choose **Create New Event on Selection**. 

[[http://jemromerol.github.io/media/event-creation.png|align=center|alt=event creation]]

If you have previously calculated the characteristic function of the signal, the new event will appear on the maximum value of the function at the selected interval. If you have not calculated a characteristic function, the event will appear in the middle of the interval. 





##Undoing and redoing changes 

Remember that you can undo/redo changes by using Undo ([[http://jemromerol.github.io/media/edit-undo.png|align=center|alt=edit undo]]) and Redo ([[http://jemromerol.github.io/media/edit-redo.png|align=center|alt=edit redo]]) tools.
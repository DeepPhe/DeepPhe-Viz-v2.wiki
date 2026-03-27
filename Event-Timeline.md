# Event Timeline
Displays patient-related events over time.

![ET](images/ET_All_Patient_Events.png)

1. Event Occurrence
2. Event Selection \
2.1. Hover Information
3. Date Anchors
4. Filtering
5. Collapsing Lane
6. Zoom Functionality
7. Color Coding

## Features

### 1. Event Occurrence
- This is a key that shows what each symbol on the timeline represents

### 2. Event Selection
- If you wish to view an event inside a patient document
1. Select the event by clicking it in the Event Timeline
2. You will get a confirmation of the click by the event becoming outlined
3. Scroll down to the Patient Event Timeline
4. Select a document that is highlighted 
5. The Patient Document will now appear below the Patient Event Timeline, with the Event you selected outlined
![ET](images/Selected_Event_ET.png)

### 2.1 Hover Information
Hovering over an event shows:
- Duration
- Occurrence
- Concept name

![hover_ET](images/hover_ET.png)

### 3. Date Anchors
- There are opaque dotted lines that vertically go through the timeline. They represent specified dates from patient documents

![data anchor](images/date_anchor.png)

### 4. Filtering
- If you wish to filter events on the Event Timeline to display events from a single document
1. Select a document from the Patient Event Timeline
2. Change the tab from 'All Patient Events' to 'Filtered Patient Events' by selecting it in the dropdown
3. Events showing in the Event Timeline will now only be associated with the Patient Document that was selected
![filter_by_document](images/Filtered_Patient_Events_button.png)

### 5. Collapsing Lanes
- If you wish to collapse lanes to a heatmap view for compact visualization.
1. Select the caret arrow on the right end of the lane you wish to collapse.
2. The lane will collapse, you will then be able to see a condensed heat map of the lane instead.
3. If you wish to reverse this action, simply click the caret button again.
![collapse](images/Collapsed_Lanes_ET.png)

### 6. Zoom Functionality
- If you wish to adjust the timeline range that is visible
1. Click the end of the blue timeline bar
2. Slide it while holding the click to your desired position
3. Repeat the same steps on the other side until you have reach your desired timeline range
   ![timeline range](images/zoom_bar.png)

### 7. Color Coding
- Red indicates negated events
- Green indicates non-negated events
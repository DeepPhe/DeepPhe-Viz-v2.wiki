# Event Timeline

## Overview

The Event Timeline provides a chronological visualization of patient-related
events extracted from clinical data. It enables users to explore when events
occurred, identify patterns, and navigate to supporting documentation.

---

## When to Use

Use the Event Timeline when you need to:
- Understand the sequence of treatments or conditions
- Identify clusters or gaps in care
- Explore trends over time
- Navigate to related clinical documents

---

## Flow Summary

1. Scan events across the timeline
2. Hover to inspect event details
3. Select an event
4. Navigate to related documents (see **Event Document Flow**)

---

## Related Views

- **Event Timeline**: Displays all patient-related events over time
- [Patient Document Timeline](Patient-Document-Timeline): Displays documents associated with events
- [Event Document Flow](Event-Document-Flow): Explains how events map to documents

---

![ET](images/ET_All_Patient_Events.png)

---

## Features

### 1. Event Occurrence

This legend defines the symbols used in the timeline to represent different
types of events.

**What’s happening:**
Each symbol corresponds to a specific event type or category.

**Why it matters:**
Users can quickly interpret the meaning of events without inspecting each one individually.

---

### 2. Event Selection

To view an event within a patient document:

1. Select an event in the Event Timeline
2. The selected event will be outlined
3. Scroll to the Patient Document Timeline
4. Select a highlighted document
5. The document appears with the selected event highlighted

![ET](images/Selected_Event_ET.png)

**Why it matters:**
This connects high-level timeline exploration to detailed clinical context.

---

### 2.1 Hover Information

Hovering over an event displays:
- Duration
- Occurrence count
- Concept name

![hover_ET](images/hover_ET.png)

**Why it matters:**
Quickly inspect event details without changing context.

---

### 3. Date Anchors

Opaque dotted vertical lines represent key dates extracted from patient documents.

![data anchor](images/date_anchor.png)

**Why it matters:**
Provides temporal reference points for aligning events with clinical milestones.

---

### 4. Filtering

To display events from a single document:

1. Select a document from the Patient Document Timeline
2. Change the dropdown from **"All Patient Events"** to **"Filtered Patient Events"**
3. The timeline updates to show only related events

![filter_by_document](images/Filtered_Patient_Events_button.png)

**What’s happening:**
The timeline dynamically updates based on the selected document context.

---

### 5. Collapsing Lanes

To switch to a compact heatmap view:

1. Click the caret on the right side of a lane
2. The lane collapses into a heatmap
3. Click again to expand

![collapse](images/Collapsed_Lanes_ET.png)

**Why it matters:**
Helps visualize event density when working with large datasets.

---

### 6. Zoom Functionality

To adjust the visible time range:

1. Click and drag either end of the timeline range bar
2. Adjust both sides to refine the visible window

![timeline range](images/zoom_bar.png)

**Why it matters:**
Focus on specific time periods without losing overall context.

---

### 7. Color Coding

- **Green**: Confirmed (non-negated) events
- **Red**: Negated events (e.g., "no evidence of disease")

**Why it matters:**
Quickly distinguish between confirmed and explicitly denied clinical events.

---

## System Behavior

- Events are extracted from clinical documents using concept recognition
- Multiple occurrences of the same event may appear across time
- Filtering updates the timeline dynamically
- Collapsing lanes aggregates event density into a heatmap

---

## Example

A user investigating chemotherapy treatments can:
- Identify when a drug (e.g., Carboplatin) was administered
- Observe treatment frequency
- Select an event to review supporting documentation

---

## Notes & Edge Cases

- Events may appear multiple times due to repeated mentions
- Negation detection may not be fully accurate
- Filtering may result in empty views if no matches exist
- Zooming changes visibility, not underlying data

---

## Related Documentation

- See [Event Document Flow](Event-Document-Flow) for how selected events map to documents
# Patient Document Timeline

## Overview

The Patient Document Timeline displays all clinical documents associated with
a patient in chronological order. Each document is represented as a point on
the timeline, allowing users to quickly navigate and correlate documentation
with events.

---

## When to Use

Use the Patient Document Timeline when you need to:
- Browse all available patient documents
- Locate documentation within a specific time period
- Identify documents related to specific events
- Navigate to detailed clinical notes

---

## Flow Summary

1. Scan documents across the timeline
2. Use color to identify document types
3. Select a document
4. Review document content or correlate with events

---

## Related Views

- **Event Timeline**: Displays events over time
- **Event Document Flow**: Shows how events map to documents

---

![Patient Documents Timeline](images/base_PDT.png)

---

## Features

### 1. Document Episode Type

This legend defines the meaning of each colored circle on the timeline.

**What’s happening:**
Each color represents a different type or category of document (e.g., visit type, note type).

**Why it matters:**
Users can quickly distinguish between different types of clinical documentation without opening each one.

---

### 2. Document Selection

To select a document:

1. Click a circle on the Patient Document Timeline
2. The selected document will gain a black outline

![Document selected](images/Selected_Document_PDT.png)

**What’s happening:**
The selected document becomes the active focus in the interface.

**Why it matters:**
Selecting a document allows users to:
- View its full content
- Filter related events (in the Event Timeline)
- Explore connections between documents and events

---

### 3. Zoom Functionality

To adjust the visible timeline range:

1. Click and drag either end of the timeline range bar
2. Adjust both sides to refine the visible window

![timeline range](images/zoom_bar_2.png)

**Why it matters:**
Enables users to focus on specific time periods while maintaining overall context.

---

## System Behavior

- Documents are plotted based on their associated dates
- Multiple documents may exist on the same date
- Selecting a document may update other views (e.g., filtering events)
- Timeline updates dynamically when interacting with other components

---

## Example

A user reviewing a patient’s history can:
- Identify clusters of documents around key treatment periods
- Select a document from a specific date
- Use the selected document to filter events in the Event Timeline

---

## Notes & Edge Cases

- Multiple documents may overlap on the same date
- Some documents may not be associated with visible events
- Timeline density may increase significantly for patients with extensive records
- Zooming changes visibility, not the underlying data

---

## Related Documentation

- See [Event Document Flow](Event-Document-Flow) for how documents and events connect  
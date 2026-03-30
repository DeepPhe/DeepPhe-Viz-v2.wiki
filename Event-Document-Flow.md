# Event Document Flow

## Overview

The Event Document Flow allows users to trace how a selected treatment event
(e.g., Carboplatin) is represented across patient documents. It connects events
from the treatment timeline to supporting clinical documentation, enabling
quick navigation and contextual understanding.

---

## Flow Summary

1. Select an event from the treatment timeline
2. View documents associated with the selected event
3. Select a document
4. Review highlighted concepts within the document

---

## Key Concepts

- **Event**: A treatment or clinical occurrence (e.g., Carboplatin).
- **Treatment Lane**: A visual timeline displaying events over time.
- **Document**: A clinical note associated with the patient.
- **Concept**: A highlighted term within a document (e.g., medications, conditions).

---

## Visual Indicators

- **Black outline (Event)**: Indicates the selected time span which contains event(s).
- **Yellow ring (Document)**: Indicates documents that contain the selected event.
- **Black outline (Document)**: Indicates the currently selected document.
- **Highlighted text (Concepts)**: Extracted concepts within the document.

---

## Step-by-Step Workflow

### Step 1: Select an Event

![step 1](images/EDF_1.png)

In the treatment lane, multiple highlighted (black outline) segments may appear.
These represent different time spans of the same event.

**What’s happening:**
The system groups multiple occurrences of the same event (e.g., Carboplatin) across time.

**Why it matters:**
This allows users to view all instances of a treatment without needing to select each occurrence individually.

---

### Step 2: View Related Documents

![step 2](images/EDF_2.png)

In the Patient Document Timeline, some documents (circles) are highlighted with a yellow ring.

**What’s happening:**
The system scans document text and highlights those that contain the selected event.

**Why it matters:**
Users can quickly identify relevant documents without manually searching through each one.

---

### Step 3: Select a Document

![step 3](images/EDF_3.png)

Selecting a document is indicated by a black outline around the circle.

**What’s happening:**
The selected document becomes the active focus for review.

**Why it matters:**
This allows users to inspect specific documentation tied to the selected event.

---

### Step 4: Review Document Content

![step 4](images/EDF_4.png)

The selected document appears below the Patient Document Timeline, with highlighted concepts.

**What’s happening:**
The system extracts and highlights key concepts within the document.

**Why it matters:**
This helps users quickly identify important clinical information without reading the entire document.

---

## Example

If a user selects **"Carboplatin"**:
- All Carboplatin events are highlighted in the treatment lane
- Documents mentioning Carboplatin are highlighted in the timeline
- Selecting a document reveals highlighted concepts such as medications, dosages, or related treatments

---

## Notes & Edge Cases

- Multiple time spans may represent the same event.
- Not all documents will contain the selected event.
- Concept highlighting depends on extraction accuracy.
- Some documents may contain partial or indirect references to the event.

---
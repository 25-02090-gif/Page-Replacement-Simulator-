# 📖 User Guide
## Page Replacement Simulator

---

### Step 1: Open the System

Open the **Page Replacement Simulator**. The Home page will appear, showing the Input, Results, and History sections.

### Step 2: Select an Algorithm

Under the **Input** section, click the "Select Algorithm" dropdown menu.

Choose one of the following algorithms:

| Algorithm | Description |
|---|---|
| **FIFO** | Replaces the page that has been in memory the longest. |
| **LRU** | Replaces the page that has not been used for the longest time. |
| **Optimal** | Replaces the page that will be used farthest in the future. |

### Step 3: Enter the Page Reference String

In the **Page Reference String** field, enter the sequence of page numbers you want to simulate.

**Example:**
```text
1 2 3 4 5 6 7
```

You can separate the page numbers using spaces or commas.

### Step 4: Enter the Number of Page Frames

In the **Number of Page Frames** field, enter the number of available memory frames.

**Example:**
```text
3
```

Make sure to enter a positive whole number greater than zero.

### Step 5: Run the Simulation

After entering all the required information, click the **Run Simulation** button.

The system will automatically process the page reference string using the selected algorithm.

### Step 6: View the Simulation Results

After running the simulation, check the **Results** section.

The table displays the following information:

- **Reference** – Shows the sequence of page numbers entered.
- **Frame 1, Frame 2, etc.** – Shows the pages stored in each memory frame.
- **Status** – Shows whether each page request is a `HIT` or `FAULT`.

### Step 7: Check the Summary

Below the results table, the system displays four important results:

| Result | Description |
|---|---|
| **Page Faults** | Total number of pages not found in memory. |
| **Page Hits** | Total number of pages already found in memory. |
| **Hit Ratio** | Percentage of successful page requests. |
| **Fault Ratio** | Percentage of unsuccessful page requests. |

### Step 8: View the History

Go to the **History** section at the bottom of the Home page.

You can view previous simulation records, including:

- Date and Time
- Algorithm Used
- Page Reference String
- Number of Frames
- Page Faults
- Page Hits

### Step 9: Clear History

To remove all previous simulation records:

1. Click the **Clear History** button.
2. A confirmation message will appear.
3. Click **Yes** to clear all history records.

### Step 10: Open the About Section

Click the **About** button on the left sidebar.

This section displays:

- Information about the simulator
- Basic page replacement concepts
- Supported algorithms and their descriptions
- Names and email addresses of the developers

---

**End of User Guide**

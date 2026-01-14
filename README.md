# Z-Algorithm Visualizer Pro

A high-performance, interactive web-based visualizer for the Z-Algorithm, a linear-time string matching algorithm. This tool is designed to facilitate the understanding of Z-box logic, window shifting, and prefix matching mechanics through real-time animation.

## Features

* **Interactive Variable Tracking**: Real-time dashboard monitoring the values of `i` (current index), `L` (left boundary), `R` (right boundary), and total character comparisons.
* **Visual Z-Boxes**: Dynamic highlighting of the [L, R] window range to demonstrate how the algorithm avoids redundant character comparisons.
* **Comparison Analytics**: A dedicated counter to track the efficiency of the algorithm by observing every character-to-character evaluation.
* **Dual-Row Synchronization**: Parallel visualization of the string prefix against the current suffix to clarify how match lengths are determined.
* **Playback Control Suite**:
* **Automated Execution**: Continuous animation of the algorithm's logic.
* **Manual Step-Control**: Granular navigation allowing users to move forward or backward through the execution history.
* **Adjustable Speed**: User-defined animation delays ranging from 100ms to 2000ms.



## Technical Stack

* **HTML5**: Structured semantic markup for data representation.
* **CSS3**: Advanced layout techniques including Flexbox and Absolute Positioning to ensure a stable, flicker-free interface.
* **Vanilla JavaScript**: Logic implementation using a state-history architecture without external library dependencies.

## Algorithm Overview

The Z-algorithm constructs an array  where each element  represents the length of the longest common prefix between the string  and the suffix of  starting at index .

1. The algorithm maintains a **Z-box** , representing the rightmost interval where  is a prefix of .
2. When the current index  exceeds ,  is calculated via manual comparison, and the box is updated.
3. When  is within , the algorithm utilizes previously computed  values to derive  in constant time, extending the box only when necessary.

## Installation and Usage

This is a client-side application that requires no installation or server-side environment.

1. Clone the repository:
```bash
git clone https://github.com/your-username/z-algorithm-visualizer.git

```


2. Open `index.html` in a modern web browser.
3. Input the desired **Pattern** and **Text** in the configuration panel.
4. Utilize the **Start / Resume** button to begin the visualization.

## Color Legend

| Style | Description |
| --- | --- |
| **Blue Outline** | Indicates the current index `i` being processed. |
| **Red Highlight** | Represents a character comparison (Match or Mismatch). |
| **Green Highlight** | Indicates a successful prefix match. |
| **Translucent Green** | Represents the active Z-box  window. |
| **Slate Gray** | Indicates the separator character (`$`) used for string concatenation. |

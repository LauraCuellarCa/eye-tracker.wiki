Welcome to the eye-tracker wiki!

1. Project Overview
2. System Architecture
3. Component Breakdown
4. Technologies and Libraries Used
5. How Components Interact
6. Implementation Details
7. Usage Guide
8. Analysis Tools
9. Future Improvements

# Eye Tracking Analysis System

## Project Overview

The Eye Tracking Analysis System is a Python-based software solution designed to track and analyze user gaze patterns on visual stimuli such as advertisements, interfaces, or products. It uses computer vision and machine learning techniques to detect eye movements, estimate gaze locations, and generate meaningful visualizations of attention patterns.

This project enables researchers, UX designers, and marketers to gather quantitative data about where users focus their attention, how long they dwell on specific elements, and the sequence in which they scan content.

![Eye Tracking System] *(Replace with actual screenshot)*

## System Architecture

The application follows a modular architecture that separates concerns into distinct components:

```
Eye Tracking Analysis System
├── Detection Layer (eye_detector.py)
├── Estimation Layer (gaze_estimator.py)
├── Data Management Layer (data_collector.py)
├── Visualization Layer (visualizer.py)
├── Stimulus Presentation Layer (stimulus.py)
└── Main Application Layer (main.py)
```

These components communicate through well-defined interfaces, making the system extensible and maintainable.

## Technologies and Libraries

### Core Technologies:
- **Python 3.8+**: Primary programming language
- **MediaPipe**: Facial landmark detection and tracking
- **OpenCV**: Computer vision operations and image processing
- **NumPy**: Numerical computations and array operations
- **Tkinter**: Graphical user interface

### Key Libraries:
- **MediaPipe Face Mesh**: Provides 468 facial landmarks for precise eye tracking
- **Matplotlib/Seaborn**: Data visualization and heatmap generation
- **Pandas**: Data structuring and analysis
- **Scikit-learn**: Machine learning for gaze estimation calibration
- **PIL/Pillow**: Image processing tasks

## Component Breakdown

### 1. Eye Detection Module (`eye_detector.py`)

This module handles facial landmark detection and eye tracking through:
- MediaPipe Face Mesh to detect and track 468 facial landmarks
- Extraction of eye contours from the landmark set
- Calculation of eye aspect ratio for blink detection
- Real-time visualization of detected eye regions

```python
# Core functionality sample
def detect_eyes(self, frame):
    # Convert to RGB for MediaPipe
    rgb_frame = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
    
    # Process the frame with MediaPipe
    results = self.face_mesh.process(rgb_frame)
    
    # Extract eye landmarks and process them
    # ...
```

### 2. Gaze Estimation Module (`gaze_estimator.py`)

This module converts eye positions to screen coordinates through:
- Feature extraction from eye landmarks
- Calibration process using reference points
- Machine learning-based mapping (linear regression model)
- Filtering and smoothing of gaze predictions

```python
# Gaze estimation process
def estimate_gaze_point(self, eye_data):
    eye_features = self.extract_eye_features(eye_data)
    predicted_point = self.mapping_model.predict([eye_features])[0]
    # Apply smoothing and bounds checking
    # ...
```

### 3. Data Collection Module (`data_collector.py`)

This module manages recording and processing of eye tracking data:
- Recording of gaze points with timestamps
- Fixation detection algorithm
- Data export to CSV format
- Calculation of fixation metrics

```python
# Fixation detection
def get_fixations(self, max_distance=50, min_duration=0.1):
    # Group close gaze points that remain stable for min_duration
    # ...
```

### 4. Visualization Module (`visualizer.py`)

This module generates data visualizations:
- Heatmaps showing attention density
- Scanpath visualizations showing gaze sequence
- Areas of Interest (AOI) analysis with metrics
- Overlay of visualizations on original stimuli

```python
# Heatmap generation
def generate_heatmap(self, fixations, image_path=None):
    # Create heatmap from fixation data
    # Apply Gaussian blur for smoothing
    # Overlay on stimulus image if provided
    # ...
```

### 5. Stimulus Presentation Module (`stimulus.py`)

This module handles the display of visual content:
- Loading and displaying stimulus images
- AOI definition interface
- Stimulus sequencing for experiments
- Support for both OpenCV and Tkinter display methods

```python
# Stimulus presentation
def display_with_tkinter(self, stimulus_path):
    # Create Tkinter window
    # Load and display the image
    # Set up interaction handlers
    # ...
```

### 6. Main Application (`main.py`)

This module ties everything together:
- Application user interface with Tkinter
- Webcam management and threading
- Experiment workflow control
- Results management

```python
# Main application loop
def webcam_loop(self):
    # Get webcam frame
    # Detect eyes
    # Estimate gaze
    # Record data if active
    # Update UI
    # ...
```

## How Components Interact

The system follows this data flow:

1. **Input**: Webcam captures user's face and eyes
2. **Detection**: MediaPipe detects facial landmarks, EyeDetector extracts eye features
3. **Estimation**: GazeEstimator converts eye features to screen coordinates
4. **Collection**: DataCollector records and processes gaze data
5. **Analysis**: Fixations are identified and metrics calculated
6. **Visualization**: Visualizer generates heatmaps, scanpaths, and AOI analyses
7. **Output**: Results are displayed to the user and saved to disk

## Calibration Process

The system uses a 9-point calibration procedure:
1. Points are shown at known screen locations
2. The user looks at each point
3. Eye features are recorded for each point
4. A regression model is trained to map eye features to screen positions
5. The model is used for all subsequent gaze estimation

## Areas of Interest (AOI) Analysis

The system supports defining regions of interest on stimuli:
1. Users draw rectangles on important content areas
2. Each area is named (e.g., "Logo", "Call to Action")
3. During analysis, the system calculates:
   - Time to first fixation for each AOI
   - Total fixation time per AOI
   - Fixation count per AOI
   - Percentage of total attention per AOI

## Result Types

### 1. Heatmaps
- Color-coded visualization showing attention density
- Red areas indicate high attention, blue areas low attention
- Can be overlaid on original stimulus

### 2. Scanpaths
- Connected points showing sequence of eye movements
- Numbered to show order
- Size indicates fixation duration
- Color indicates progression over time

### 3. AOI Metrics
- Tabular data with quantitative metrics per AOI
- Visualizations highlighting AOIs with their associated metrics

## Data Storage

- Raw gaze data: CSV files in `data/` directory
- Analysis results: Visualizations in `results/` directory
- Stimulus materials: Images in `static/` directory

## Performance Considerations

- MediaPipe Face Mesh provides real-time performance on modern hardware
- Multithreading is used to separate UI from processing pipeline
- Smoothing algorithms reduce jitter in gaze estimation
- Fixation detection parameters are configurable to balance sensitivity

## Future Development Possibilities

1. **Improved Gaze Estimation**:
   - Integration with more advanced eye tracking algorithms
   - Support for head position invariance
   
2. **Extended Analysis Tools**:
   - Statistical comparisons between stimuli
   - Aggregate analysis across multiple participants
   
3. **Additional Visualizations**:
   - 3D attention maps
   - Temporal attention evolution
   
4. **Enhanced Stimuli Support**:
   - Video stimulus support
   - Dynamic web page tracking
   - Interactive content analysis

## Limitations

- Requires good lighting conditions for optimal performance
- Works best when the user is at a consistent distance from the webcam
- Precision is lower than commercial eye tracking hardware
- Requires calibration for each user session

## Installation and Setup

See the project README for detailed installation instructions and requirements.




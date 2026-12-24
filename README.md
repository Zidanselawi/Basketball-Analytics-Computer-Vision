# Basketball Analytics with Computer Vision

An end-to-end basketball video analysis system built with Python and deep learning. The project combines object detection, multi-object tracking, court keypoint detection, team classification, ball possession analysis, and tactical visualization to transform raw game footage into an annotated basketball analysis video.

## Key Features

- **Player Detection and Tracking:** Detects basketball players with YOLO and tracks them across video frames using ByteTrack.
- **Basketball Detection and Tracking:** Detects the ball, selects the strongest detection, filters incorrect detections, and interpolates missing positions.
- **Court Keypoint Detection:** Detects basketball court keypoints to support court mapping and spatial analysis.
- **Team Assignment:** Classifies players into two teams using jersey appearance and a vision-language model.
- **Ball Possession Analysis:** Estimates which player has possession of the ball.
- **Pass and Interception Detection:** Identifies possession changes between teammates and opposing teams.
- **Tactical Court View:** Projects player positions from the video onto a top-down basketball court representation using homography.
- **Player Speed and Distance:** Estimates player movement distance and speed from tactical positions.
- **Annotated Video Output:** Combines detections, tracking, team assignments, possession, passes, interceptions, tactical view, and movement metrics into a processed video.

## Technologies

- Python
- YOLO (Ultralytics)
- ByteTrack (Supervision)
- OpenCV
- PyTorch
- Hugging Face Transformers (CLIP)
- NumPy
- Pandas
- Homography and perspective transformation

## Project Structure

```text
Basketball-Analytics-Computer-Vision/
├── ball_aquisition/                 # Ball possession analysis
├── configs/                         # Model and output configuration
├── court_keypoint_detector/         # Court keypoint detection
├── drawers/                         # Video overlays and visualizations
├── images/                          # Basketball court reference images
├── input_videos/                    # Source basketball videos
├── models/                          # Trained detection model weights
├── output_videos/                   # Generated annotated videos
├── pass_and_interception_detector/  # Pass and interception analysis
├── speed_and_distance_calculator/   # Player movement metrics
├── stubs/                           # Cached detection and tracking results
├── tactical_view_converter/         # Top-down court projection
├── team_assigner/                   # Player team classification
├── trackers/                        # Player and ball tracking
├── training_notebooks/              # Model training notebooks
├── utils/                           # Video, bounding-box, and cache utilities
└── main.py                          # Main analysis pipeline
```

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Zidanselawi/Basketball-Analytics-Computer-Vision.git
   cd Basketball-Analytics-Computer-Vision
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   ```

   Windows:

   ```bash
   venv\\Scripts\\activate
   ```

   macOS / Linux:

   ```bash
   source venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Run the Pipeline

Run the main script from the repository root:

```bash
python main.py
```

The pipeline reads the configured input video, performs detection and analysis, and saves the annotated result to:

```text
output_videos/output_video.avi
```

The current entry-point configuration uses `input_videos/video_3.mp4` and the trained model weights stored in `models/`.

## Model Training

The `training_notebooks/` directory contains notebooks for:

- Basketball ball detection
- Basketball court keypoint detection
- Basketball player detection

The trained model weights used by the analysis pipeline are stored in `models/`.

## Author

**Zidan Selawi**

GitHub: [@Zidanselawi](https://github.com/Zidanselawi)

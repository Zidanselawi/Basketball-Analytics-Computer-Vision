# Basketball Analytics & Tactical Performance Analysis with Computer Vision

An end-to-end computer vision system for analyzing basketball game footage. It combines player and ball detection, multi-object tracking, court keypoint detection, team classification, ball-possession analysis, pass and interception detection, tactical court projection, and player movement metrics in an annotated video output.

## Key Features

- **Player Detection and Tracking:** Detects players with YOLO and maintains identities across frames using ByteTrack.
- **Ball Detection and Tracking:** Selects ball detections, filters implausible movement, and interpolates missing positions.
- **Court Keypoint Detection:** Detects court landmarks to support spatial mapping.
- **Team Classification:** Uses a CLIP-based vision model to classify players by jersey appearance and maintain team assignments.
- **Ball Possession Analysis:** Estimates which player controls the ball.
- **Pass and Interception Detection:** Identifies possession changes between teammates and opposing teams.
- **Tactical Court Projection:** Uses homography to map player positions from video frames onto a top-down court view.
- **Speed and Distance Calculation:** Estimates player movement speed and distance using tactical court coordinates.
- **Annotated Video Generation:** Combines player and ball tracks, court keypoints, team possession, passes, interceptions, tactical positions, and movement metrics.

## Technology Stack

- Python
- Ultralytics YOLO
- PyTorch
- Supervision (ByteTrack)
- OpenCV
- Hugging Face Transformers (CLIP)
- NumPy
- pandas
- Pillow
- Homography and perspective transformation

## Repository Structure

```text
Basketball-Analytics-Computer-Vision/
├── main.py
├── requirements.txt
├── configs/
│   └── configs.py
├── trackers/
│   ├── player_tracker.py
│   └── ball_tracker.py
├── court_keypoint_detector/
│   └── court_keypoint_detector.py
├── team_assigner/
│   └── team_assigner.py
├── ball_aquisition/
│   └── ball_aquisition_detector.py
├── pass_and_interception_detector/
│   └── pass_and_interception_detector.py
├── tactical_view_converter/
│   ├── homography.py
│   └── tactical_view_converter.py
├── speed_and_distance_calculator/
│   └── speed_and_distance_calculator.py
├── drawers/
│   ├── ball_tracks_drawer.py
│   ├── court_key_point_drawer.py
│   ├── pass_and_interceptions_drawer.py
│   ├── player_tracks_drawer.py
│   ├── speed_and_distance_drawer.py
│   ├── tactical_view_drawer.py
│   └── team_ball_control_drawer.py
├── utils/
│   ├── bbox_utils.py
│   ├── stubs_utils.py
│   └── video_utils.py
├── images/
│   ├── basketball-court-dimensions.png
│   └── basketball_court.png
├── input_videos/
│   ├── video_1.mp4
│   ├── video_2.mp4
│   └── video_3.mp4
├── models/
│   ├── ball_detector_model.pt
│   ├── court_keypoint_detector.pt
│   └── player_detector.pt
├── stubs/
│   ├── ball_track_stubs.pkl
│   ├── court_keypoint_detector.pkl
│   ├── player_assignment.pkl
│   └── player_track_stubs.pkl
├── output_videos/
│   └── output_video.avi
└── training_notebooks/
    ├── basketball_ball_training.ipynb
    ├── basketball_court_keypoint_detection_training.ipynb
    └── basketball_player_detection_training.ipynb
```

## How It Works

The main workflow is orchestrated by `main.py`:

1. **Video Input:** Loads the configured source video, `input_videos/video_3.mp4`.
2. **Player and Ball Detection:** Runs the trained YOLO models on video frames.
3. **Tracking:** Uses ByteTrack for player identities and processes ball detections across frames.
4. **Court Keypoints:** Detects court landmarks for spatial mapping.
5. **Ball Track Refinement:** Filters incorrect ball detections and interpolates missing positions.
6. **Team Assignment:** Classifies players into teams using jersey appearance with CLIP.
7. **Possession Analysis:** Determines the player associated with ball possession.
8. **Passes and Interceptions:** Analyzes changes in possession and team assignments.
9. **Tactical Projection:** Uses court keypoints and homography to transform player positions into a top-down court representation.
10. **Movement Metrics:** Calculates player distance and speed from tactical positions.
11. **Visualization:** Draws tracking, possession, event, tactical, and movement information.
12. **Video Output:** Saves the annotated result to `output_videos/output_video.avi`.

## Installation

The trained YOLO model weights are managed with Git LFS.

1. Install [Git LFS](https://git-lfs.com/).
2. Initialize Git LFS:

   ```bash
   git lfs install
   ```

3. Clone the repository:

   ```bash
   git clone https://github.com/Zidanselawi/Basketball-Analytics-Computer-Vision.git
   cd Basketball-Analytics-Computer-Vision
   ```

4. Create and activate a virtual environment:

   **Windows (PowerShell):**

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   **macOS / Linux:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

5. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

The team-classification component loads the `patrickjohncyh/fashion-clip` model through Hugging Face Transformers when team assignments are computed rather than loaded from the saved stub.

## Usage

Run the pipeline from the repository root:

```bash
python main.py
```

The configured pipeline reads `input_videos/video_3.mp4`, loads the trained weights from `models/`, and uses saved tracking and keypoint data from `stubs/` when available. The annotated output is written to:

```text
output_videos/output_video.avi
```

## Main Components

- **`main.py`** — coordinates the complete basketball analysis pipeline.
- **`trackers/`** — player detection and ByteTrack tracking, plus ball detection and track refinement.
- **`court_keypoint_detector/`** — extracts court landmarks from video frames.
- **`team_assigner/`** — assigns players to teams using CLIP-based jersey appearance classification.
- **`ball_aquisition/`** — estimates the player in possession of the ball.
- **`pass_and_interception_detector/`** — detects passes and interceptions from possession and team assignments.
- **`tactical_view_converter/`** — validates court landmarks and projects player positions using homography.
- **`speed_and_distance_calculator/`** — calculates player movement metrics.
- **`drawers/`** — renders analysis results onto video frames.
- **`utils/`** — provides video, bounding-box, and cached-data utilities.
- **`stubs/`** — stores serialized detection, tracking, and team-assignment results for reuse.

## Model Training

The `training_notebooks/` directory contains separate workflows for:

- Basketball ball detection
- Basketball court keypoint detection
- Basketball player detection

The trained weights used by the main pipeline are stored in `models/`.

## Author

**Zidan Selawi**

[GitHub Profile](https://github.com/Zidanselawi)

# Badminton Tracker · Video Analysis

[![Recommended Python](https://img.shields.io/badge/Python-3.10%20to%203.12-3776AB)](README_PORTABLE.md)
[![PyTorch](https://img.shields.io/badge/PyTorch-CUDA%20%7C%20MPS%20%7C%20CPU-EE4C2C)](requirements_repro.txt)
[![License](https://img.shields.io/badge/Code-MIT-238636)](LICENSE)

Track the shuttle and both players in a badminton match. Turn a single video into annotated footage, court positions, estimated running distances and an interactive dashboard.

**[Try the live dashboard](https://kanfanle233.github.io/badminton-analytics/)** · [Setup for Windows and macOS](README_PORTABLE.md) · [Detailed guide in Chinese](GUIDE.zh-CN.md) · [Dashboard source](https://github.com/kanfanle233/badminton-analytics)

![Tracking the shuttle and players in a badminton rally](docs/images/demo.gif)

## What the analysis shows

| Question | How to read the results |
| --- | --- |
| Where did the shuttle go? | TrackNet estimates its position in each frame. Check the detection timeline for gaps. |
| How far did each player move? | YOLOv8 pose detection and ByteTrack follow each player. Court calibration converts image positions into estimated distances. |
| Can I inspect a particular shot? | Pause the dashboard video to compare the frame with its court map and speed chart. |

## Quick start

Use Python 3.10–3.12 in a clean environment. Install [Git LFS](https://git-lfs.com/) to download the model weights. For NVIDIA acceleration, follow the [CUDA setup instructions](README_PORTABLE.md) before installing dependencies.

```bash
git lfs install
git clone https://github.com/kanfanle233/badminton-tracker.git
cd badminton-tracker
git lfs pull
python -m pip install -r requirements_repro.txt
```

### Analyze the included clip

These court corners belong to [short.mp4](inputs/short.mp4). Run this command from the project folder.

```bash
python run_pipeline.py --input-video inputs/short.mp4 --court-points "352,342,628,343,944,527,52,532"
```

### Analyze another match

Save your clip as `inputs/match.mp4`. Run the command below to open the court selector. Click the four court corners clockwise from the top left. Repeat calibration whenever the camera angle changes.

```bash
python run_pipeline.py --input-video inputs/match.mp4
```

### View the results

The program exports dashboard files to `frontend/public/data/`. Start the local server from the project folder.

```bash
python -m http.server 8080 --bind 127.0.0.1 --directory frontend
```

Open [localhost:8080](http://localhost:8080/). The [public demo](https://kanfanle233.github.io/badminton-analytics/) shows a separate set of sample clips.

![Dashboard showing synchronized video and court analysis](docs/images/frontend_dashboard.png)

## Documentation

- [Command options, sample results and troubleshooting](GUIDE.zh-CN.md)
- [Project report](REPORT_DRAFT.md)
- [Upstream attribution and project changes](UPSTREAM_ATTRIBUTION.md)

## Credits and license

This course project adapts [ychenfen/badminton-pipeline-repro](https://github.com/ychenfen/badminton-pipeline-repro). The upstream project provides the tracking and rendering workflow. This edition adds macOS support, dashboard export, interactive charts and tracking quality reports.

The [MIT license](LICENSE) covers project code. Third-party software, including [D3.js](frontend/src/vendor/LICENSE), retains its own terms. The MIT grant excludes model weights, sample videos and datasets.

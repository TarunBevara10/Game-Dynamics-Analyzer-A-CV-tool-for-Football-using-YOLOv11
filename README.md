# ⚽ Game Dynamics Analyzer: A Computer Vision Approach to Football using YOLO

---

## 🧠 Project Overview

**Game Dynamics Analyzer** is a deep learning–based system designed to automatically detect, track, and analyze player and ball movements in football match footage.  
Using the **YOLOv11 (Ultralytics)** architecture and classical computer vision methods, the project automates key aspects of sports analytics—reducing manual effort while providing actionable insights for coaches, analysts, and fans.

---

## 🎯 Objectives

The system aims to bridge the gap between raw match footage and meaningful analytics by:

- Detecting and tracking players, referees, and the football in real time.  
- Classifying players into teams using **jersey color clustering**.  
- Calculating and visualizing player movements and total distances covered.  
- Providing annotated visual outputs for performance and strategy evaluation.

---

## ⚙️ Methodology

The project follows a modular computer vision pipeline integrating YOLO detection, optical flow tracking, and clustering-based classification.

### 1. **Frame Extraction & Preprocessing**
- Frames are extracted from match videos using **OpenCV**.  
- Each frame is resized and preprocessed for YOLO input compatibility.

### 2. **Object Detection with YOLOv11**
- YOLOv11 detects three main entities:
  - Players  
  - Referees  
  - Football  
- Each detection includes bounding boxes, class labels, and confidence scores.

### 3. **Object Tracking**
- YOLO’s built-in tracking assigns **unique IDs** to detected objects across frames.  
- Ensures consistent tracking of each player, referee, and the ball.

### 4. **Team Classification**
- Extracts pixel values inside each player’s bounding box.  
- Uses **K-Means Clustering** to identify dominant jersey colors.  
- Groups players into **Team A** and **Team B** based on color dominance.

### 5. **Camera Motion Estimation**
- Employs **Lucas–Kanade Optical Flow** to estimate camera movement.  
- Adjusts player trajectory analysis by compensating for frame motion.

### 6. **Player Movement Analysis**
- Computes distances between bounding box centers over consecutive frames.  
- Accumulates total movement per player (in pixels).  
- Outputs real-time motion tracking visualization.

### 7. **Visualization**
- Annotated video output displaying:
  - Bounding boxes with IDs and team colors  
  - Player movement paths  
  - Referee and ball tracking  
- Generates summary statistics such as total distance covered per player.

---

## 🧰 Tools and Libraries

| Component | Technology |
|------------|-------------|
| Object Detection | YOLOv11 (Ultralytics) |
| Video Processing | OpenCV |
| Team Classification | Scikit-learn (K-Means) |
| Motion Analysis | Optical Flow (Lucas–Kanade) |
| Visualization | Matplotlib, NumPy |
| Language | Python 3.10 |

---

## 📆 Project Timeline

| Week | Milestone |
|------|------------|
| **Week 1 (Apr 4–10)** | Setup, YOLOv11 integration, initial detections |
| **Week 2 (Apr 11–17)** | Object tracking and jersey color-based team classification |
| **Week 3 (Apr 18–24)** | Optical flow, motion compensation, distance calculation |
| **Week 4 (Apr 25–28)** | Visualization, testing, and final system integration |

---

## 📊 Evaluation Metrics

| Evaluation Aspect | Metric / Method | Goal |
|--------------------|------------------|------|
| **Detection Accuracy** | YOLO confidence & visual inspection | Reliable object detection |
| **Tracking Consistency** | ID stability across frames | Continuous player tracking |
| **Team Classification** | Visual validation via jersey color | Correct team grouping |
| **Distance Estimation** | Pixel-based motion path validation | Accurate movement analysis |

---

## 💡 Results & Impact

- **Automated Analytics:** Reduced manual tagging through real-time detection and tracking.  
- **Strategic Insights:** Generated movement statistics and team formations from match footage.  
- **Scalable Framework:** Can be extended to compute advanced metrics such as:
  - Ball possession
  - Passing patterns
  - Heatmaps and tactical visualizations  
- **Educational Value:** Provides a reproducible example for applying computer vision in sports analytics.

---

## 🧩 Key Achievements

- Integrated YOLOv11 for accurate detection of players, referees, and football.  
- Implemented color clustering to distinguish between team uniforms.  
- Compensated for camera motion using Lucas–Kanade optical flow.  
- Produced annotated match visualizations with movement and tracking metrics.  

---

## 🧠 Future Work

- Integrate real-world coordinate mapping (homography) for metric unit distance.  
- Add event-based analytics like passes, goals, and possession graphs.  
- Expand to other sports domains using transferable detection architectures.

---

## 📚 References

- [YOLOv11 Documentation](https://docs.ultralytics.com/models/yolo11/)  
- [Roboflow Football Player Dataset](https://universe.roboflow.com/roboflow-jvuqo/football-players-detection-3zvbc/dataset/14)  
- Lucas, B. D., & Kanade, T. (1981). *An Iterative Image Registration Technique with an Application to Stereo Vision.*

---

## 👥 Team Members

| Name | Role |
|------|------|
| **Tarun Bevara** | Model Integration & Tracking |
| **Shirin Meher Dalawai** | Visualization & Evaluation |
| **Anand Prasad Varma Challagali** | Team Classification & Motion Analysis |

---

## 🏁 Conclusion

The **Game Dynamics Analyzer** successfully demonstrates how modern computer vision and deep learning techniques can automate football match analysis.  
By combining **YOLO-based detection**, **tracking**, **color clustering**, and **optical flow**, the system transforms match footage into actionable, data-driven insights — paving the way for future research and development in **AI-driven sports analytics**.

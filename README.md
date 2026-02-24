# Malpractice Detection in Examination Halls

## Overview
This project is an AI-powered prototype designed to detect malpractice and suspicious activities in examination halls using advanced computer vision techniques. While the current prototype operates via webcam, the architecture is designed for real-world implementation using CCTV camera feeds for large-scale monitoring. By leveraging MediaPipe, OpenCV, and YOLO, the system actively tracks pupil movements, gaze directions, and hand gestures to alert invigilators in real-time about potential cheating behaviors, such as unnatural side-glances or peer-to-peer communication attempts.

## Key Features
- **Gaze Tracking & Peer Interaction Detection:** Monitors gaze direction vectors to determine if examinees are looking at each other or constantly looking away.
- **Eye Movement Sensitivity:** Enhanced detection accuracy for tracking suspicious side glances, prolonged distractions, and irregular eye movements.
- **Hand, Mesh, and Object Detection:** Identifies if a student is holding unauthorized items (e.g., mobile phones, notes) during an exam.
- **Face Occlusion Detection:** Recognizes when a student is covering their mouth or face, which is a common indicator of whispered communication.
- **Real-time Alerts:** Provides instant, context-aware notifications to exam supervisors strictly when malpractice scenarios are identified, minimizing false alarms.

## Technologies Used
- **Python**: Core programming language.
- **OpenCV**: For real-time computer vision and image processing.
- **MediaPipe**: For high-fidelity face mesh, iris tracking, and hand gesture recognition.
- **YOLO (You Only Look Once)**: For rapid and accurate object detection.
- **NumPy**: For numerical and matrix operations.

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/malpractice-detection.git
   cd malpractice-detection
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the detection script:**
   ```bash
   python main.py
   ```

## Usage
1. Ensure your webcam is properly connected and accessible.
2. Launch the application using the command above. 
3. The system will immediately begin tracking eye movements, facial landmarks, and hand gestures in real-time.
4. If the system detects any suspicious activity indicative of malpractice, it will trigger an on-screen alert.

## Future Enhancements
- **Enhanced Object Recognition:** Fine-tuning YOLO models to accurately detect a wider array of tiny, unauthorized items used for cheating.
- **Adaptive Alert System:** Integrating adaptive machine learning algorithms to learn from past data and significantly reduce the false positive rate.
- **CCTV Integration:** Scaling the system to support multiple native CCTV feeds for realistic, comprehensive coverage of large examination halls.

## Contributing
Contributions to improve this project are warmly welcomed! Please feel free to fork the repository, submit a pull request, or open an issue to discuss proposed changes or report bugs.

## License
This project is licensed under the MIT License.

## Acknowledgments
A special thanks to the communities and contributors behind OpenCV, MediaPipe, and YOLO for providing the powerful open-source tools that serve as the foundation of this project.

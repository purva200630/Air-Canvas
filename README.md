Air Canvas: Virtual Drawing with MediaPipeA computer vision application that turns your webcam into a digital canvas. Using Hand Gesture Recognition, you can draw in the air, switch colors, and clear the screen without ever touching your mouse or keyboard.
 
 Key Features:
 Real-Time Tracking: Utilizes MediaPipe's 21-point hand landmark model for sub-millisecond latency.
 Gesture-Based Controls: * Index Finger (Landmark 8): Your digital "pen."
 Pinch Gesture: Distance between Thumb (4) and Index (8) acts as a "lift pen" toggle.
 Dynamic Palette: Choose between Blue, Green, Red, and Yellow.
 Dual-Window View: See your drawing overlaid on your camera feed and on a clean white canvas.

Tech Stack & RequirementsLanguage:
Python 3.10+Libraries: * OpenCV (Image processing)
MediaPipe 0.10.20 (AI Tracking
NumPy (Coordinate arrays)

Installation & SetupSince MediaPipe can be sensitive to Python versions, follow these exact steps:
Clone the projectBashgit clone https://github.com/infoaryan/Air-Canvas-with-ML.git
cd Air-Canvas-with-ML
Install the specific compatible version of MediaPipeBashpip install opencv-python numpy mediapipe==0.10.20
Run the scriptBashpython air_canvas_ml.py

Navigation GuideActionGesture / MovementDrawMove your Index Finger across the screen.
Change ColorHover your Index Finger over the color buttons at the top.Stop DrawingPinch your Thumb and Index finger together.Clear CanvasHover over the CLEAR button in the top-left corner.Quit AppPress the 'q' key on your keyboard.

How it Works 
(Under the Hood)The script captures the $(x, y)$ coordinates of the index finger tip. 
If the distance between the thumb and index finger is greater than a specific threshold (30 pixels), the coordinates are stored in a deque.
The cv2.line function then connects these points sequentially to create a smooth drawing effect.
By using multiple deques, the system can remember and draw different colors simultaneously without them bleeding into each other.

TroubleshootingAttributeError:
'mediapipe' has no attribute 'solutions': This means your MediaPipe version is too new.
Run pip install mediapipe==0.10.20.Webcam not opening: Ensure no other app (Zoom, Teams) is using the camera. 
Change cv2.VideoCapture(0) to 1 if using an external webcam.
Drawing is inverted: The code uses cv2.flip(frame, 1) to create a mirror effect, making it intuitive to move your hand.
Future Enhancements[ ] Add a "Save" button to export the drawing as a PNG.
 Implement an "Eraser" tool
 Add a thickness slider based on hand-to-camera distance.

# fixations
Documentation of a pan-tilt-zoom camera that fixates on different human features, thus creating different personalities of gaze.

I used an Axis V5915 ptz network camera with a 30x optical zoom controlled by a python script which sent HTTP GET requests over ethernet to the cameras VAPIX ptz api. To find features such as mouths, noses, hands, and eyes, I used the YOLO11n Pose model. I then used PID control to pan, tilt, and zoom the camera towards these features detected by the computer vision model.

Conceptually, I experimented with different fixations to give the camera. If YOLO11n Pose detected a given feature, say a nose, then the camera would move and zoom to fill up the frame with that feature. I also experimented with a "triangle gaze" which moves from one eye to another, to a mouth, and repeats which is supposedly a flirtatious way of looking. Ultimately the most effective gesture the camera produced, which suggested the most personality, was when it fixated on the mouth.

When installed in the 2026 Experimental Capture exhibition, I set up a monitor with a live feed from the pan tilt camera in the room. People in the room were sometimes aware of this video feed and tried to get the camera to follow them while others were unaware as the camera candidly and slowly zoomed to their mouths. The installation forced those looking at the video feed from the camera to engage in the personality of looking of the camera in the space they occupied.

<img width="1600" height="960" alt="target_grid" src="https://github.com/user-attachments/assets/d9d92270-da4d-4405-b0cd-a97a5b00b985" />

<img width="1920" height="960" alt="target_grid" src="https://github.com/user-attachments/assets/189251b1-8a69-4d41-be3f-a007b81ab496" />

<img width="3520" height="1600" alt="Fixations" src="https://github.com/user-attachments/assets/62c00cf3-720a-4e82-8323-fb94faaf88da" />

<img width="1280" height="640" alt="target_grid" src="https://github.com/user-attachments/assets/d8f8c890-f152-4cff-a609-bef957b65c07" />

<img width="1920" height="960" alt="target_grid" src="https://github.com/user-attachments/assets/a1d73d34-4bae-4e79-a798-172908c8237d" />

<img width="2240" height="1280" alt="target_grid" src="https://github.com/user-attachments/assets/f2e01f93-77bf-43ef-9aba-b1cbfa6dbaef" />

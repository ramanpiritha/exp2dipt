# Exp.No-02:IMAGE ACQUISITION USING WEB CAMERA

## Aim:

 To write a python program using OpenCV to capture the image from the web camera and do the following image manipulations.
 
i) Write the frame as JPG 

ii) Display the video 

iii) Display the video by resizing the window

iv) Rotate and display the video

## Software Used

Anaconda - Python 3.7

## Algorithm

Step 1:Initialize the webcam using cv2.VideoCapture(0) to start capturing video frames.

Step 2:Capture a frame.

Step 3:Show the captured frame in a window using cv2.imshow()

Step 4:Perform image manipulations

Step 5:Save the processed image.

## Program:

### Developed By:Piritharaman R

### Register No:212223230148

### import libraries
```
import cv2
import matplotlib.pyplot as plt
from IPython.display import clear_output
import time
```
### on the webcamera and read the image
```
capture=cv2.VideoCapture(0)
ret, frame=capture.read()
```
### save as frame and stop the webcamera
```
if ret:
    cv2.imwrite("captured.jpg",frame)
capture.release()
```
### read the image to display
```
read_image=cv2.imread("captured.jpg")
```
### Display the captured image
```
plt.imshow(read_image[:,:,::-1])
plt.title("Captured Image")
plt.axis('off')
plt.show()
```
### video capture
```
captured=cv2.VideoCapture(0)
for i in range(50):
    ret, frame =captured.read()
    if not ret:
        break
    frame_rgb_color=cv2.cvtColor(frame,cv2.COLOR_BGR2RGB) #convert to BGR to RGB
    clear_output(wait=True) #wait for clear image
    plt.imshow(frame_rgb_color)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)
captured.release()
```
### Rotate and display the image
```
rotate = cv2.VideoCapture(0)
for i in range(50):
    ret, frame = rotate.read()
    if not ret:
        break
    rotated_frame = cv2.rotate(frame, cv2.ROTATE_90_CLOCKWISE)
    frame_rgb_color = cv2.cvtColor(rotated_frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb_color)
    plt.title('Rotate video')
    plt.axis('off')
    plt.show()
    time.sleep(0.07)
rotate.release()
```
## Output

### i) Write the frame as JPG image

<img width="491" height="382" alt="image" src="https://github.com/user-attachments/assets/34428710-0aa5-4bfd-b2fe-26afd99c44f9" />


### ii) Display the video

<img width="480" height="365" alt="image" src="https://github.com/user-attachments/assets/e4e1bb97-493c-4aae-b8a8-42d2e03c9904" />


### iii) Display the video by resizing the window

<img width="486" height="377" alt="image" src="https://github.com/user-attachments/assets/56c86a19-639a-4993-a5bc-8cefc9dae06c" />


### iv) Rotate and display the video

<img width="288" height="382" alt="image" src="https://github.com/user-attachments/assets/32da5a3c-5dc8-4f93-8e34-9019dd9beee9" />


## Result:
Thus the image is accessed from webcamera and displayed using openCV.

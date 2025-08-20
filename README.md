# Drowsiness Detection System

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green?logo=opencv&logoColor=white)
![Dlib](https://img.shields.io/badge/Dlib-FaceLandmarks-orange)

---

## 🚀 Overview
The **Drowsiness Detection System** is a computer vision project that monitors eye activity in real-time using a webcam and alerts when a person is **drowsy** or **falling asleep**.  

It is especially useful for:
- 🚗 **Driver Monitoring Systems**  
- 🏭 **Workplace Safety**  
- 🧑‍💻 **Fatigue Monitoring**  

---

## 🧠 How It Works
1. Captures video frames from the webcam.  
2. Detects the face and extracts **68 facial landmarks** using Dlib.  
3. Computes the **Eye Aspect Ratio (EAR)** to classify the state:  
   - 🟢 **Active** (eyes open)  
   - 🟡 **Drowsy** (slow blinking)  
   - 🔴 **Sleeping** (eyes closed for long duration)  
4. Displays real-time status on the screen.  

---



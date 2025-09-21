#  Autonomous Driving Project

##  Overview
This project focuses on building an **Autonomous Driving System** that can detect **lanes and road objects** like cars, buses, bikes, traffic signals, and signs in real-time.  
We implemented **YOLOv11** for object detection and **Hough Transform** for lane detection.  
The project was developed as part of **Infosys 5.0 Internship**.

---

##  Tech Stack
- **Programming:** Python, Jupyter Notebook  
- **Frameworks:** YOLOv11 (Ultralytics), PyTorch  
- **Libraries:** OpenCV, NumPy, Matplotlib  
- **Tools:** Google Colab, SQL (for dataset management)  

---

##  Project Structure

Autonomous_Driving_Project/
│── code/ # Jupyter Notebook
│ └── autonomous_driving.ipynb
│
│── presentation/ # PPT Presentation
│ └── Autonomous_Driving_PPT.pptx
│
│── output/ # Demo video
│ └── demo_video.mp4
│
│── README.md # Project documentation


---

##  Features
- Lane Detection using **Canny Edge Detection + Hough Transform**  
- Object Detection with **YOLOv11**  
- Real-time evaluation using **Precision, Recall, mAP**  
- Dataset collected from **Kaggle, Roboflow, manual images**  

---

##  Results
- **Car Detection Accuracy:** 95%  
- **Bike Detection Accuracy:** 97%  
- **Traffic Sign Detection:** 93%  
- **Lane Detection:** Robust across multiple scenarios  

---

##  Authors
- **Yannam Papa**  
- Team Members 
- Mentor: Jaya Darshana  

---

##  Future Scope
- Real-time deployment on embedded devices  
- Training with more diverse datasets (night, fog, rain conditions)  
- Integration with path planning and collision avoidance systems  

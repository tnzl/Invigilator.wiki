****Problem Statement:****

COVID-19 has shifted paradigms to online solutions especially in education. This project, Invigilator is aimed at the biggest issue of online education i.e fair exams. The Invigilator is an AI proctor with an aim to: 
 
**"Generate warnings about actions that are indicative of unfair means and perform tasks expected of an exam invigilator"**

The invigilator will be able to monitor the student's video feed in real-time and generate warnings based on the tasks mentioned below. This will significantly reduce the load on human invigilators. It will generate warnings but there will always be a need for a human to make decisions based on information processed by the Invigilator. 

The invigilator can drastically reduce the cost of conducting exams by increasing the number of students a teacher can invigilate in an exam.

****Tasks(Model Predictions):****
The convolutional neural network-based hydra-net model will predict the following tasks:
1. Number of people in the frame 
2. Bounding box
3. Direction of face, aka gaze = roll + pitch + yaw
4. Person's id periodically
5. Emotions like confused, angry, surprised, etc.
6. Anti-spoofing
7. Gender maybe

**Approach**:
1. Feature extraction using a pre-trained CNN backbone.
2. Predict multiple tasks as mentioned above.
3. Deploy algorithms to process the above predictions to generate warnings.

ML Research in the past few years has been more focused on reducing the size of the models in every aspect(time, memory, computation, data). The project is also focused on the same direction so as to make it available even on mobile devices.

****Issues**:**
At present most of the online exam proctoring systems instead of monitoring students in real-time perform basic face recognition in regular intervals(5sec) because of the large computation requirement of algorithms. 
Some of the main issues are:
1. High inference time i.e not real-time invigilation.
2. Computationally very expensive to deploy.
3. False positives should be very low so as not to disturb students. 

****Opportunities**:**
1. Multi-tasking HydraNets along with Recurrent Neural Net may reduce inference time drastically. 
2. Model optimization to reduce inference time and computation cost.
3. 2020 has presented a situation which is a stimulus to the online exam problem hence an opportunity to stitch the vast amount of research already done about each task mentioned above and implement an optimized model with the state of the art practices. 

This is an aspect in which many online education platforms can improve upon and move towards a greater goal where teachers do what they do the best, teaching and the rest of their responsibilities are automated.
****Problem Statement:****

COVID-19 has shifted paradigms to online solutions especially in education. This project, Invigilator is aimed at the biggest issue of online education i.e exams. The Invigilator is an AI proctor with an aim to: 
 
**"Generate warnings about actions that are indicative of unfair means and perform tasks expected of an exam invigilator"**

Research in the past few years has been more focused on reducing the size of the models in every aspect(time, memory, computation, data). The project is also focused on the same direction so as to make it available even on mobile devices.

****Tasks(Model Predictions):****
1. Number of people in the frame 
2. Bounding box
3. Direction of face, aka gaze = roll + pitch + yaw
4. Person's id periodicallyGender maybe
5. Emotions like happy, angry, surprised, etc.
6. Anti-spoofing
7. Gender maybe

**Approach**:
1. Feature extraction using a pre-trained backbone.
2. Predict multiple tasks as mentioned above.
3. Deploy algorithms to process the above predictions to generate warnings.

****Issues**:**
1. High inference time.
2. Computationally very expensive to deploy.
3. False positives should be very low so as not to disturb students. 

****Opportunities**:**
1. Multi-tasking HydraNets along with Recurrent Neural Net may reduce inference time drastically. 
2. Model optimization to reduce inference time and computation cost.
3. 2020 has presented a situation which is a stimulus to the online exam problem hence an opportunity to stitch the vast amount of research already done about each task mentioned above and implement an optimized model with the state of the art practices. 


# Timelens_AI
A WRO 2026 robot system which helps ensure optimal museum environments, while helping visitors visualize grayscale paintings in color.
# Made by Team Turath Dynamics - WRO 2026 Lebanon (Future Innovators Junior)
<img width="910" height="566" alt="robot_landscape" src="https://github.com/user-attachments/assets/4cc9b098-08aa-4147-bdbf-a48dfff4d261" />

# Our Team:
## About us:
Turath Dynamics is a robotics team from Lebanon participating in the WRO Future
Innovators 2026 competition.
Our mission is to preserve cultural heritage through robotics and artificial intelligence. We believe that technology
can make museums more interactive, educational, and engaging while helping protect valuable historical artifacts.
Our project combines autonomous robotics, computer vision, artificial intelligence, and environmental monitoring
into a single smart museum assistant. Throughout the development process, we designed, programmed,
assembled, tested, and improved our robot through multiple iterations to achieve a reliable and practical solution.
## Vision:
We envision museums where visitors can interact naturally with intelligent robots that guide them, explain
historical artifacts, restore old photographs using AI, and help protect museum collections through continuous
environmental monitoring.
# Project Summary
1. Museums play a vital role in preserving the cultural heritage of civilizations. They protect valuable artifacts,
historical photographs, and archaeological discoveries that tell the story of humanity. However, traditional museum
visits often provide limited interaction between visitors and exhibits, making it difficult—especially for younger
generations—to fully engage with history.
2. At the same time, museum collections require constant monitoring to protect them from environmental hazards
such as excessive temperature, humidity, smoke, or water leaks. Even small changes in environmental conditions
can permanently damage priceless artifacts.
3. To address these challenges, our team developed Timelens AI, an autonomous museum robot that combines
robotics, artificial intelligence, and environmental monitoring into one intelligent platform.
4. The robot autonomously navigates through the museum, guides visitors, recognizes historical artifacts using
computer vision, presents educational information on its display, restores old black-and-white photographs through
AI colorization, and continuously monitors the museum environment to protect valuable collections.
5. By integrating these technologies into a single system, Turath Dynamics enhances the visitor experience while
supporting museum staff in preserving cultural heritage.
# Problem Statement
- Many museums still rely on traditional information boards and human tour guides. While these methods provide
useful information, they often offer limited interaction and may not fully engage visitors.
- Furthermore, museums face several additional challenges:
- Visitors may not fully understand the historical significance of artifacts.
- Old photographs have lost their original colors over time.
- Environmental conditions must be monitored continuously to prevent damage.
- Museum staff cannot always supervise every exhibition area simultaneously.
# Project Objectives and Flow
- Develop an autonomous robot capable of navigating safely inside museums.
- Recognize historical artifacts using artificial intelligence.
- Display educational information about museum exhibits.
- Restore historical black-and-white photographs using AI colorization.
- Monitor temperature and humidity continuously.
- Detect smoke and water leaks to protect museum collections.
- Alert museum staff immediately when dangerous conditions are detected.
- Increase visitor engagement through interactive technologies.
- Demonstrate how robotics and AI can help preserve cultural heritage.
# How the robot works:
## Step 1: Autonomous Patrol
When the robot is powered on, it begins patrolling the museum autonomously using the pan and tilt camera. During movement, it continuously scans its surroundings using the Raspberry Pi Camera and searching for visitors through ArUco markers.
## Step 2: Visitor Detection and Navigation
The robot detects visitors wearing an ArUco marker using its camera and OpenCV. After identifying the marker, it estimates the visitor's position and distance, then navigates toward them automatically.
## Step 3: Interactive Museum Guide
Once the visitor is reached, the robot welcomes them and introduces the selected exhibit.
The screen displays:
Artifact Name; Historical Period; Estimated Age; Historical Story; Cultural Importance
The speaker can also provide audio explanations, making the experience more engaging
## Step 4 (The Main Point): Historical Image Colorization
Many historical photographs exist only in black and white. To make them easier to understand, the robot uses an AI colorization model that generates realistic color versions.
The visitor can compare the original image with the colorized painting.
This creates a richer and more immersive learning experience.
## Step 5: Environmental Protection System
While guiding visitors, the robot continuously monitors the museum environment using multiple sensors.
**The system measures:**
Temperature; Humidity; Smoke; Water Leaks
If abnormal conditions are detected:
A warning message appears on the LCD.
The buzzer sounds immediately.
The cooling fan activates automatically when required.
This helps museum staff respond quickly and protects valuable artifacts from damage.
# Hardware Design
The robot uses two controllers working together:
Raspberry Pi for Artificial Intelligence, Computer Vision, Navigation, and Image Processing.
Arduino Uno for Environmental Monitoring, LCD Control, Alarm System, and Sensor Management.
## Robot Mechanical Structure
The robot is built on a compact four-wheel mobile chassis designed for smooth movement inside museums.
The camera is mounted on the front of the robot to provide a wide field of view for visitor tracking and artifact recognition.
The LCD screen is installed at the front where visitors can easily read the displayed information.
The Raspberry Pi and Arduino are securely mounted inside the robot body, while the sensors are positioned to maximize environmental monitoring accuracy without affecting robot movement.
The modular structure allows future upgrades, including additional sensors, improved AI hardware like the Hailo AI Hat for better ML models, or advanced navigation systems.
The chassis is enclosed by a 3D Printed enclosure, designed by me.
# Software Design
### Raspberry Pi Software
Responsible for advanced intelligent operations:
- Python programming.
- Artificial Intelligence models.
- Computer Vision using OpenCV.
- ArUco marker recognition.
- AI colorization.
### Arduino Software
Responsible for real-time hardware control:
- Reading environmental sensors.
- Controlling the LCD display.
- Activating the buzzer.
- Operating the cooling fan.
- Managing emergency alerts.
**This separation allows each controller to focus on its specific tasks, improving speed, reliability, and system performance.**
### Sensor Monitoring Flow
<img width="926" height="710" alt="Screenshot 2026-12-04 211708" src="https://github.com/user-attachments/assets/a5b10f28-6137-4bd0-bcf0-83a8354831b8" />






Dictionary for commonly used terms in the domain of Autonomous Vehicles

## Sensors

* **Cameras:** Multiple cameras, often with varied fields of view, are employed. Cameras can capture a wealth of information like the track's texture, markings and boundaries. Advanced computer vision can help in determining optimal racing lines.

* **LiDAR:** LiDAR uses pulsed laser beams to measure distances between the sensor and surrounding objects. It creates a high-resolution, 3D map of the environment, which is essential for precise navigation and for accurate detection of track boundaries (cones) and obstacles within a wide range

* **IMUs (Inertial Measurement Units):** These are critical for racing applications. IMUs measure the vehicle's specific force, angular rate, and sometimes the magnetic field surrounding the vehicle, using a combination of accelerometers and gyroscopes. They provide data on the car's movement and orientation, which is crucial for high-speed maneuvers.

* **High-Accuracy GPS:** While standard GPS has a typical accuracy of a few meters, high-precision GPS systems used in racing can pinpoint a car's location to within a few centimeters. This accuracy is vital for understanding the car's position on the track and for precise lap timing.

* **Wheel Speed Sensors:** These provide real-time data on how fast each wheel is spinning. Comparing wheel speeds can help detect conditions like wheel slip, which might mean the car is losing traction.

* **G-Force Sensors:** These measure the car's lateral, longitudinal, and vertical accelerations. This information can be crucial for optimizing performance during rapid acceleration, braking, and cornering.

* **Temperature Sensors:** Monitoring temperature is essential in racing. Sensors can be placed on tires to monitor their temperature (and by extension, their grip level), on brakes (to avoid overheating), and throughout the engine and drivetrain.

* **Torque Sensors:** These can measure the torque being applied at various points in the drivetrain, helping to optimize power delivery for maximum acceleration and grip (i.e. utilised in traction management software).

## Perception

* **Computer Vision:** Uses cameras to detect and classify objects in the environment. Techniques may include convolutional neural networks (CNNs) for object detection and classification, and semantic segmentation for understanding different sections of the road or track.
    Sensor Fusion: Combines data from multiple sensors (like LiDAR, RADAR, cameras) to get a unified and more accurate view of the environment.

## Mapping & Localization

* **SLAM (Simultaneous Localization and Mapping):** A fundamental problem in robotics, SLAM aims to construct or update a map of an unknown environment while simultaneously keeping track of the agent's location within it.

* **GraphSLAM:** A variant of SLAM, it’s a smoothing algorithm that formulates the SLAM problem as a full maximum-likelihood estimation problem. GraphSLAM breaks down the SLAM problem into two smaller problems: estimation (creating a large graph out of the data) and optimization (adjusting the graph to improve the map and the vehicle trajectory).

## Planning & Control

* **Path Planning:** Determines the best and safest route for the vehicle to take, from lane changes to navigating intersections. This involves algorithms like A*, D*, or RRT (Rapidly-exploring Random Trees) to determine a safe and efficient trajectory from the current position to the desired destination.

* **Model Predictive Control (MPC):** A method used to control the car's movements by optimizing over a set of possible trajectories.

* **Behavior Planning:** Determines the car's high-level behavior; should it overtake, maintain position, pit, etc. This can be based on finite state machines or more complex methods like reinforcement learning.

* **Pose Estimation:** Refers to the process of determining the position and orientation (or "pose") of an object or individual. In the context of computer vision and deep learning, human pose estimation often refers to the detection of body parts and their spatial orientation from images or videos. However, when we discuss autonomous vehicles, pose estimation typically focuses on the vehicle's own position and orientation within its environment.

These are a few areas where pose estimation is useful:

* **Vehicle Localisation:** Determining the vehicle's precise position (latitude, longitude, altitude) and orientation (yaw, pitch, roll) within its environment is crucial. For example, on a race track, even a few centimeters off the optimal racing line can make a big difference in performance.
High-accuracy GPS, IMUs (Inertial Measurement Units), and other sensors provide data that, when fused together, allow for robust vehicle pose estimation.

* **Sensor Calibration:** Multiple sensors (LiDAR, cameras) on the vehicle continuously capture data. Understanding the pose and alignment of each sensor relative to the vehicle and to each other is crucial for accurate data fusion.

* **Motion Estimation:** Beyond static pose, estimating the vehicle's motion (like velocity and angular rate) is essential for dynamic tasks like path planning and control. This is often done with Kalman filters or particle filters that consider both sensor data and vehicle dynamics

## Machine Learning

* **Deep Learning:** Deep learning is a subset of machine learning that uses neural networks with many layers (hence "deep"). These neural networks attempt to simulate the behavior of the human brain, allowing it to "learn" from large amounts of data.
  
* **Convolutional Neural Networks (CNNs):** CNNs are a type of deep learning model particularly well-suited for processing grid-like data such as images. Their architecture is designed to automatically and adaptively learn spatial hierarchies of features from images. This makes CNNs highly effective for tasks like object recognition and scene understanding, both of which are crucial for autonomous vehicles. In racing, a CNN might be trained to recognize the track's boundaries, other vehicles, or specific markers.

## Reinforcement Learning (RL):

* Reinforcement Learning is a type of machine learning where an agent learns by interacting with its environment and receiving feedback in the form of rewards or penalties. The agent seeks to maximize its cumulative reward over time.

* **Deep Reinforcement Learning:** This is a fusion of deep learning with RL. Neural networks are used to approximate the optimal strategy in complex environments. This method is gaining traction in racing simulations to develop highly competent racing agents.

* **Transfer Learning:** Training deep learning models from scratch requires a lot of data and computational power. Transfer learning is a technique where a model developed for one task is reused as the starting point for a model on a second task.

## Safety & Robustness

* **Formal Methods:** These are techniques to prove the correctness of algorithms, ensuring they behave as expected.

* **Fault Detection and Recovery:** Algorithms monitor the system's health and take corrective actions in case of failures.

* **Software-in-the-loop Testing (SIL):** A method of testing and validating code in a simulation environment in order to quickly and cost-effectively catch bugs and improve the quality of the code.

## Optimisation

* **Genetic Algorithms & Evolutionary Strategies:** Used for optimisation problems, these algorithms can help fine-tune parameters for maximum performance on the track.

* **Kalman Filters & Particle Filters:** These are recursive algorithms used for estimating the state of a system from noisy observations, aiding in localization and sensor fusion.



# Introduction

Motion control defines **how** the vehicle moves.

Motion control is not concerned with anything other than changing the speed and direction of the vehicle to match any instructions that are provided to the motion control unit. 

It does not need to understand road signs, cones, road conditions, etc. only that "go" means "go" and "stop" means "stop".

The motion control unit receives instructions from the autonomous missions and adjusts the vehicle controls as requested. This could include things such as "heavy deceleration" or "sharp right turn" because the mission control is aware up upcoming corners or obstructions and understands the motion control adjustments that need to take place. 

Motion control changes vehicle's motion by decoding the message and breaking it up to send requests to each individual component that needs to be changed.

# Sending a Motion Control Message

The motion control unit is a ROS2 Node that is subscribed to a ROS2 topic called `/cmd`.

The type of message it is expecting to receive on this topic is called `AckermannDriveStamped`. This message is a `AckermannDrive` message that is time stamped with a `std_msgs` header. 

```
# AckermannDrive.msg

float32 steering_angle          # desired virtual angle (radians)
float32 steering_angle_velocity # desired rate of change (radians/s)
float32 speed                   # desired forward speed (m/s)
float32 acceleration            # desired acceleration (m/s^2)
float32 jerk                    # desired jerk (m/s^3)
```

```
# AckermannDriveStamped.msg

std_msgs/Header header
AckermannDrive  drive
```
The `AckermannDrive.msg` file has several comments inside for how to use the parameters.
http://docs.ros.org/en/jade/api/ackermann_msgs/html/msg/AckermannDrive.html


---


To send an `AckermannDriveStamped` message to the motion control unit, a ROS node needs to first create a publisher for the `/cmd` topic with the message type `AckermannDriveStamped`.

```
self.publisher = self.create_publisher(AckermannDriveStamped, '/cmd', 10)
```

Next it needs to populate the message parameters of the message.

```
# assign current time and a string to identify the message
header = Header()
header.stamp = self.get_clock().now().to_msg()
header.frame_id = "odom"

# assign the desired control values
msg_drive = AckermannDrive()
msg_drive.steering_angle = 0.0
msg_drive.steering_angle_velocity = 0.0
msg_drive.speed = 0.0
msg_drive.acceleration = 1.0
msg_drive.jerk = 0.0

# create the stamped message
msg_stamped = AckermannDriveStamped()
msg_stamped.header = header
msg_stamped.drive = self.acceleration_info()
```
And then send the message to `/cmd`.
```
# publish the message
self.publisher.publish(msg_stamped)
```

---

When this message is received by the motion control unit, the physical components will be adjusted to match the specified values as best as possible.

> Note:
> 
>Within the simulated environment, the vehicle's motion control is updated automatically after sending the message to `/cmd`. When our system is to be installed onto a real vehicle, drivers will need to be created to control the hardware in response to the `/cmd` messages.

---

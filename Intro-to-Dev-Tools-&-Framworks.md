# Development Tools & Frameworks Guide

We use many different development tools to develop the various modules in our Autonomous System. 
This guide serves as an introduction to all our development tools and frameworks
A common theme you will notice is that we use a container platform called Docker in which all our tools operate.

## General Development Tools
Normal development platforms which all members need to install and configure on their personal computer(s):

* General Code Editor or Development Environment: [VSCode recommended](https://code.visualstudio.com/download)
* Git / [Github Desktop](https://desktop.github.com/) - Need a [Github student developer pack](https://education.github.com/pack) (can link to personal Github acc) 
* Python: [Download latest version](https://www.python.org/downloads/) 

## Docker
### What is Docker?
Docker is platform that provides the ability to package and run an application in a loosely isolated environment called a container. Docker Container Engine (the platform upon which the individual containers run) operates on all major operating systems.

### Why use Docker?
Docker allows for a consistent environment (hardware & software agnostic) to be setup for software development & testing, thereby guaranteeing that software will operate the same way on any two machines. This is particularly important for mission critical applications like ours, where we need to ensure that when testing, running & compiling our software the outputs are the same and are not influenced by either hardware or software configuration.

### Learn:
Quick Docker lesson (10 min): https://www.youtube.com/watch?v=gAkwW2tuIqE

More-relaxed lesson (1 hour): https://www.youtube.com/watch?v=pg19Z8LL06w

Additional Concepts (5 min): https://www.youtube.com/watch?v=rIrNIzy6U_g


## Github
### What is Github?
GitHub is a developer platform that allows developers to create, store, manage and share their code. It is based on the Git software, which is a distributed version control system that tracks changes in any set of computer files, usually used for coordinating work among programmers who are collaboratively developing source code during software development. 

Github also provides many other project management tools including access control, bug tracking, software feature requests, task management, continuous integration, and wikis for every project.

### Why use Github
Github provides all the tools necessary to neatly manage the software development lifecycle of our autonomous project. It is the industry standard when working on software in large teams and therefore also teaches members relevant professional skills.

### Learn:
Github Basics (10 min): https://www.youtube.com/watch?v=HkdAHXoRtos

Advanced Tips 'n Tricks (10 min): https://www.youtube.com/watch?v=ecK3EnyGD8o

## Special Development Tools:

Some of the development tools require powerful hardware to operate and are complicated to setup. To allow all members to easily access these tools, we have worked with the IT Team to deploy these tools on dedicated servers at WSU. These servers can be accessed by our team remotely using the Horizon software, which can be installed on any computer. 

### ROS 2 (Robot Operating System 2)
What is it?
The Robot Operating System (ROS) is a set of software libraries and tools for building robotics applications. From drivers and state-of-the-art algorithms to powerful developer tools, ROS has a plethora of open source tools to rapidly develop robotics projects.

Why use it?
Provides many powerful and useful features, which enables us to speed up development. Additionally the ROS 2 platform, is well-documented and the underlying architecture is tailored for robotics applications.

[Basic ROS concepts](https://docs.ros.org/en/humble/Concepts/Basic.html) (topics, nodes, actions, etc.)

### NVIDIA TAO Toolkit

What is TAO Toolkit? 
Nvidia's Training and Optimization (TAO) toolkit is an neural network development and optimization framework based on the concept of [transfer learning](https://blogs.nvidia.com/blog/2019/02/07/what-is-transfer-learning/) . 

Why use TAO Toolkit? 
We use TAO Toolkit, because it allows us to rapidly develop and test our object detection and computer vision modules. Additionally, as NVIDIA is a key partner of ours, it allows us to showcase their platform through our work.

### Install Guide:
If you're keen to install these tools directly on your personal computer, we have detailed installation guides: [ROS 2 & TAO Toolkit Install Guide](ROS-2-&-TAO-Toolkit-Install-Guide)
# Development Tools & Frameworks Guide

We use many different development tools to develop the various modules in our Autonomous System. 
This guide serves as an introduction to all our development tools and frameworks
A common theme you will notice is that we use a container platform called Docker in which all our tools operate.

## General Development Tools
Normal development platforms which all members are expected to have install and configure on their personal computer(s):

    IDE - VSCode recommended
    Git / Github Desktop - need a [Github student developer pack](https://education.github.com/pack) (can link to personal Github acc)
    Python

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
### What is Github

### Why we use it

### Learn:
Github Basics: https://www.youtube.com/watch?v=HkdAHXoRtos

Tips 'n Tricks (Advanced): https://www.youtube.com/watch?v=ecK3EnyGD8o

## Special Development Tools:

Some of the development tools require powerful hardware to operate and are complicated to setup. To allow all members to easily access these tools, we have worked with the IT Team to deploy these tools on dedicated servers at WSU. These servers can be accessed by our team remotely using the Horizon software, which can be installed on any computer. 

If you're keen to install these tools directly on your personal computer, we have detailed installation guides: [ROS 2 & TAO Toolkit Install Guide](ROS-2-&-TAO-Toolkit-Install-Guide)
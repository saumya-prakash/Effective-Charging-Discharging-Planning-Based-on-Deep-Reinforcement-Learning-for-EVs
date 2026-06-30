# Autumn Semester, 2021-2022, Indian Institute of Technology, Patna

# CS-555 Big Data Computing, Mini-Project

## **Title:** Effective Charging/Discharging Planning Based on Deep Reinforcement Learning (DRL) for Electric Vehicles

### Group No. - 13
* [Sriyans (1801CS52)](1801cs52@iitp.ac.in)
* [Yash Garg (1801CS62)](1801cs62@iitp.ac.in)
* [Yash Prasad (1801CS63)](1801cs63@iitp.ac.in)
* [Saumya Prakash (1801CS68)](1801cs68@iitp.ac.in)

### Guide
* [Shivendu Mishra](shivendu0584@gmail.com)


### Presentation

[This](https://docs.google.com/presentation/d/1XpQ9WKkmr19M-jfSSOlqUXg0_lDqoG0WSa2LYsHUHtM/edit?usp=sharing) is the link to our presentation.

----------------------

## Problem Statement

Electric vehicles (EVs) are becoming very popular. Also, electricity firms are implementing a real-time electricity pricing mechanism. With the advent of smart grid, this system will only become more wisdespread. 

Assume there is an EV owner who uses his EV for meeting daily requiremnets. He can earn some money by carefully charging and discharging his EV. 

The basic intuition is that he should charge his EV when the prices are low and discharge his EV (Vehicle-to-Grid) mode when the prices are high.

One major constraint is that this should not affect the owner to meet his daily requirements, i.e., he should still be able to commute to places that he wishes to.

This constraint makes our problem tricky.


## Approach

* We solve this problem in 2 parts - predicting future price trends and then deciding whether to charge or discharge based on that.

* We use deep reinforcement learning to tackle this problem. We use an ensemble model comprising of a LSTM network and a fully connected neural network.

* The LSTM network predicts future electricity prices trends and the fully-connected network uses these trends to output a suitable action that can be taken to maximize the rewards.


## Datasets and Code

* There are 2 datasets - real-time electricity prices and details of EV (when it is put to charge and when it is removed from charging).

* The datasets can be found [here](https://github.com/wsyCUHK/Reinforcement-Learning-for-Real-time-Pricing-and-Scheduling-Control-in-EV-Charging-Stations/tree/master/data).

* The official code implementation can be found [here](https://github.com/wsyCUHK/Reinforcement-Learning-for-Real-time-Pricing-and-Scheduling-Control-in-EV-Charging-Stations).


## Requisites

* The code is written in Python3.

* It has been run on a **8-GB** RAM, **intel-i5 8250U** CPU and 5.4.0-90-generic **Ubuntu 20.04.3** LTS (Focal Fossa) SMP **x86_64** GNU/Linux machine,

* The required packages are - 
    * Numpy
    * Pandas
    * PyTorch
    * SciPy
    * MatPlotLib


## Resources

### Papers

* [Reinforcement Learning for Real-time Pricing and Scheduling Control in EV Charging Stations Shuoyao Wang, Suzhi Bi and Ying-Jun Angela Zhang](https://ieeexplore.ieee.org/document/8888199)

* [Model-Free Real-Time EV Charging Scheduling Based on Deep Reinforcement Learning, Zhqiang Wan, Haibo He, Danil Prokhorov](https://ieeexplore.ieee.org/document/8521585)

* [Electric Vehicle Charging and Discharging Algorithm Based on Reinforcement Learning with Data-Driven Approach in Dynamic Pricing Scheme Jaehyun Lee, Eunjung Lee and Jinho Kim](https://www.mdpi.com/1996-1073/13/8/1950)


### Learning

* [Introduction to Deep Reinforcement Learning (Deep RL)](https://www.youtube.com/watch?v=zR11FLZ-O9M)

* [Modern Reinforcement Learning: Deep Q Learning in PyTorch](https://www.udemy.com/course/deep-q-learning-from-paper-to-code/)

* [Deep Reinforcement Learning: Hands-on AI Tutorial in Python](https://www.udemy.com/course/deep-reinforcement-learning-a-hands-on-tutorial-in-python/)



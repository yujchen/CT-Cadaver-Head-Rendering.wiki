Hello!

This is my project for visualizing the 3D sampled data set of a CT study of a cadaver head. Program is written in C. 

![](http://i.imgur.com/Ia8ifEj.gif)

Instructions for how to use:

Scientific Visualization-CT-Cadaver Head

Student Name: Yu-Jui Chen
Email:        yujuich@gmail.com
Date:         March 6, 2017

This is my program for volume and slice rendering.

1)Compilation:  
  -Linux: A Makefile is included. Simply type "make" to compile the code. Below is the
    list of all the necessary files for compilation.
1.     - ct_head.cpp
2.     - CThead
3.     - Makefile
    After compilation is complete, an executive file called "ct_head.out" will
    be created. Run this program to start.

  -Windows:Copy the entire git bundle and open this solution in visual studio. Build and run. 

  
2)Controls and Features
  -Press 'd' to toggle between slice rendering or volume rendering.
  -While in slice rendering mode:
    -Press 'f' to switch between slicing in the z, y, or x direction, whereas 
    it was only required to slice in the z-direction. Possible extra credit?
    -Press 'a' / 's' to slide back or forth the slicing direction.






Acknowledgement:
1. Data taken on the General Electric CT Scanner and provided courtesy of North Carolina Memorial Hospital. 
Source: http://old.siggraph.org/education/materials/vol-viz/volume_visualization_data_sets.htm

2. Professor Nelson Max at UC Davis for guidance

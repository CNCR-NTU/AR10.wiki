In this part, we assume that you are using an AR10 hand fully build and that you want to make it run on your system. The steps are pretty straightforward so hopefully you will be able to get started in no time ! This installation works for both our repository and the official one.

* Clone this Git repository in the **src** folder of your ROS workstation : 
    - cd ~/<your_workstation>/src
    - git clone https://github.com/CNCR-NTU/AR10

* Install the Pololu drivers on your computer : 
    - https://www.pololu.com/docs/0J40/3.b
* Connect the hand to your computer
* Check in **Computer/dev** for files named **ttyACMx** (x being a number). You should have at least 2 of them.
     - If you have only two of them, remember the number on the **first one**.
     - If you have more, disconnect the hand and check, then reconnect to see the two new files that should appear. Remember the number on the **first one** that appears when connecting the hand.

* Go into **AR10/ar10/src** and open **ros_ar10_class.py**.
* In the **__init__** function of the class, check if the file is opening the right */dev/ttyACMx** file. "x" should be the number we told you to note. Change it if it is not the case.

And there you are, the package should be working. If you want to be extra sure, you can set all the Python scripts to executable : 
* cd ~/<your_workstation>/src/AR10
* chmod +x <pkg_name>/src/*.py

Repeat the last line for all the packages and you should be good to go.
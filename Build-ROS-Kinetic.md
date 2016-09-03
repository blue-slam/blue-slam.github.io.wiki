[ROS Build instructions](http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi)

collada_urb fails, quick hack:

`sudo ln -s /usr/include/eigen3/Eigen /usr/local/include/Eigen`

opencv fails: quick hack:

http://answers.opencv.org/question/7666/build-failure-244-unsupportedeigenmatrixfunctions/

Must use -j1 or use swap to build

[Setup swap](http://raspberrypi.stackexchange.com/questions/70/how-to-set-up-swap-space)
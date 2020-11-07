# Install ROS and Miniconda

Add script to execute
```
sudo chmod +x ros_and_conda_install.sh
```
  
Run the installation script
```
sudo ./ros_and_conda_install.sh
```

Activate environment
```
conda activate ros_env
```
Install some packages that may be necessary 
```
pip install pyyaml
```
```
pip install rospkg
```
```
pip install empy
```
```
pip install pynput
```
```
pip install numpy
```
For sort_track package:

```
pip install filterpy

```
```
conda install numba
```
```
conda install -c conda-forge matplotlib
```
```
conda install scikit-image
```
```
conda install -c anaconda scikit-learn
```
```
conda install -c conda-forge opencv=3.4.2
```
```
pip install opencv-python
```
# Create virtual environment manually:

**Create virtual environmet**:  
`
conda create --name ros_env python=2.7
`  
`
conda install -c conda-forge opencv=4.2.0=py27_0
`  

Install some other packages
```
sudo apt-get install ros-melodic-camera-info-manager-py

```
  
```
sudo apt-get install ros-melodic-codec-image-transport
```
```
pip install pyyaml
```
```
pip install rospkg
```
```
pip install empy
```

Add your paths to your bash.rc file  

```
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/home/miguel/miniconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/home/miguel/miniconda3/etc/profile.d/conda.sh" ]; then
        . "/home/miguel/miniconda3/etc/profile.d/conda.sh"
    else
        export PATH="/home/miguel/miniconda3/bin:$PATH"
    fi
fi
unset __conda_setup

# <<< conda initialize <<<
conda activate ros_env

cd ~/catkin_ws


# source ROS workspace
source /opt/ros/melodic/setup.bash
source ~/catkin_ws/devel/setup.bash
```

------------------------------------------------------------------------------------

Using Virtual Environment with ROS
----------------------------------

You can used ROS also in a virtual environment.

1. Install Miniconda with Python 2.7 and create your environment

[https://docs.conda.io/en/latest/miniconda.html](url)


2. Add your miniconda export PATH and activation to your .bashrc file
```
export PATH="/home/tello18/miniconda2/bin:$PATH"
```
```
source activate YOUR_ENV
```


3. Source the packages
```
source devel/setup.bash
```

The source command needs to be done everytime you open a new terminal, because it's outside of .bashrc.
If you add it to your .bashrc file the virtual environment won't work. Let me know if there is a other solution.
You may need to install additional packages like catkin_pkg with `pip install rospkg catkin_pkg`
For more information read:  
[https://github.com/ros-infrastructure/rep/blob/master/rep-0008.rst](url)  
[http://docs.ros.org/jade/api/catkin/html/howto/format2/installing_python.html](url)  
[https://medium.com/codeda/ros-run-python-in-virtual-env-8c579304b9c9](url)  
[https://answers.ros.org/question/285483/running-ros-in-a-tensorflow-virtual-environment/](url)

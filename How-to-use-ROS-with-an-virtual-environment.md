# Create virtual env:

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
pip install empty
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
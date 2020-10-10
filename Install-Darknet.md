The code should be compatible with OpenCV 3.2

# Install YOLOv4 
##In ROS:
```
git clone --recursive https://github.com/tom13133/darknet_ros.git
```

Edit CUDA_NVCC_FLAGS to your GPU. E.g.
`-gencode arch=compute_75,code=sm_75`

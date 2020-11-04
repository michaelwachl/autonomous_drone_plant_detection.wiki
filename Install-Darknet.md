The code should be compatible with OpenCV 3.2

they have three buffers to handle things(cache image, detection and publishing) in different stages (like in a pipeline, for raising the throughput I guess). So you need to fetch data in correct index, or will in wrong order. My solution is to also set buffers for headers. When receiving an image, save its header to the corresponding index(same as the index of image buffers) of header buffers, and finally when publishing messages, extract the corresponding header from header buffers. Or you can try to remove all the threads and handle things in one strict sequence as an image callback function (I tried, but got efficiency lost).

# Install YOLOv4 
## In ROS:
```
git clone --recursive https://github.com/tom13133/darknet_ros.git
```

Edit CUDA_NVCC_FLAGS to your GPU. E.g.
`-gencode arch=compute_75,code=sm_75`

Check these sites:  
https://developer.nvidia.com/cuda-gpus  
https://en.wikipedia.org/wiki/CUDA#Supported_GPUs


# Sort Algo
conda install numba

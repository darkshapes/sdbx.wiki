<details><summary>

  > You will want build tools for this process and a console with your compilers of choice (gcc, Visual Studio Code).  
  > ```
  > pip install --upgrade packaging wheel ninja twine
  > ```
  > To compile torch (for flash-attention, triton, etc):<br>
  > [-NVIDIA CUDA-](https://developer.nvidia.com/cuda-downloads)<br>
  > [-AMD ROCm HIP Windows-](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
  > [-AMD ROCm Linux-](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/)<br>


   > ### NVIDIA (Linux + WSL)</summary>
   1. > #### i. Get NVIDIA keys
      >  ```
      > wget https://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64/cuda-keyring_1.1-1_all.deb
      >  ```
      > **OR**
      > #### ii. Add NVIDIA to your repository sources
      > ```
      > sudo 'echo "http://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64 /" > /etc/apt/sources.list.d/cuda.list'
      > ```
   2. > #### Install Key
      > ```
      > sudo dpkg -i cuda-keyring_1.1-1_all.deb
      > ```
      >
   3. > #### Install **CUDA-TOOLKIT**
      > ```
      > sudo apt-get -y install cuda-toolkit-12-1
      > ```
  </details> 
  
  ##
   
 <details><summary>
   
> ### AMD </summary>

 - > #### thorough instructions https://github.com/vladmandic/sdnext/wiki/AMD-ROCm

</details>

Flash attention
> ```
> pip install flash-attn --no-build-isolation
> ```
then follow these instructions
https://github.com/pytorch/pytorch#from-source
> ##
>

> ##

### Development Instructions [Continue here](https://github.com/darkshapes/sdbx/wiki/Develop)
<details><summary>

  > You will want build tools for this process and a console with your compilers of choice (gcc, Visual Studio Code).  
  > ```
  > pip install --upgrade packaging wheel ninja twine
  > ```

   > ### NVIDIA </summary>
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

 - > #### thorough instructions here https://github.com/vladmandic/sdnext/wiki/AMD-ROCm

</details>

Enabling flash attention
> ```
> pip install flash-attn --no-build-isolation
> ```
then follow these instructions
https://github.com/pytorch/pytorch#from-source
> ##
>

> ##

### Development Instructions [Continue here](https://github.com/darkshapes/sdbx/wiki/Develop)
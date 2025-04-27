##

> [!TIP]
>
> ### For best results, we recommend using 3D graphics cards. Please ensure you have the current driver and installed for your card. [ [NVIDIA](https://www.nvidia.com/Download/index.aspx)+[CUDA.](https://developer.download.nvidia.com/compute/cuda/12.1.1/network_installers/cuda_12.1.1_windows_network.exe) ] [ [AMD](https://www.amd.com/en/support/download/drivers.html)+[ROCm.](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html) ]
##

>
> ### Please ensure you have the current driver installed for your card. [ [NVIDIA](https://www.nvidia.com/Download/index.aspx)+[CUDA.](https://developer.download.nvidia.com/compute/cuda/12.1.1/network_installers/cuda_12.1.1_windows_network.exe) ] [ [AMD](https://www.amd.com/en/support/download/drivers.html)+[ROCm.](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html) ]
<details open><summary>   
> ### Next, choose your graphics card type below
> ##
<details><summary>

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
 - > #### Please bear with us, We have yet to test this. If you would like to discuss this documentation, add an Issue at the top menu of the page.

</details>

>
> ##
>
 > ### then follow the [Python instructions](https://github.com/darkshapes/sdbx/wiki/Setup-:-Python). 
>
> ##
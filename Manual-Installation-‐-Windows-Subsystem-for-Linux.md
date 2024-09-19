#

> [!WARNING]
>
> #### Though more AI components are supported by WSL, sometimes these benefits may not compensate for the performance loss of virtualizing. For the best experience, we recommend using the *[Manual Install - Windows instructions](https://github.com/darkshapes/sdbx/wiki/Manual-Installation-%E2%80%90-Windows)*.


> [!TIP]
>
> ### For best results, we recommend using Shadowbox with 3D graphics cards. Please ensure you have the current driver installed for your card. [ [NVIDIA](https://www.nvidia.com/Download/index.aspx)+[CUDA.](https://developer.download.nvidia.com/compute/cuda/12.1.1/network_installers/cuda_12.1.1_windows_network.exe) ] [ [AMD](https://www.amd.com/en/support/download/drivers.html)+[ROCm.](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html) ]
<details open><summary>

  ## Windows Subsystem for Linux<hr></summary>

1. > #### Allow WSL through your firewall using Powershell with the following command in CMD:
   > ```
   > powershell New-NetFirewallRule -Program “%SystemRoot%\System32\wsl.exe” -Action Allow -Profile Domain, Private -DisplayName “Allow WSL” > -Description “Allow WSL” -Direction Outbound
   > ```
2. > #### Enable Control Flow Guard
   > ```
   > powershell Set-ProcessMitigation -Name vmcompute.exe -Enable CFG
   > ```
3. > #### i. [Download And Install Ubuntu LTS for WSL](https://learn.microsoft.com/en-us/windows/wsl/install-manual#downloading-distributions) 
   > ##### OR 
   > #### ii. Download and Install Ubuntu LTS with Windows Subsystem for Linux from Command Line
   > ```
   > wsl --install -d Ubuntu --web-download
   > ```
4. > #### Open WSL
   > ```
   > wsl
   > ```
5. > #### Ensure Latest Python and Git
   > ```
   > sudo apt-get -y install python3 python3-venv python3-pip git
   > ```
6. > #### Dedicate more system RAM by making a .wslconfig file. Follow [these instructions from Microsoft](https://learn.microsoft.com/en-us/windows/wsl/wsl-config#example-wslconfig-file)

   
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
 > ### then follow the [Python instructions](https://github.com/darkshapes/sdbx/wiki/Python-Setup#create-a-virtual-environment-in-your-current-directory). 
>
> ##

</details>
</details>

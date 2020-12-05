<h1><b>OPENCV + CUDA ON NVIDIA JETSON NANO </b></h1>

<br></br>
<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/A.png?raw=true">
<br></br>

<p>This section will explain step by step how to install and use OpenCV with CUDA support in the NVIDIA Jetson Nano Developer Kit.</p>
<p>Before starting the steps, make sure that L4T 32.2.1 / JetPack 4.2.2 is installed and that you have made all your connections correctly.</p>

<p><b>Step 1 : </b>
Open the terminal.</p>

<p><b>Step 2 : </b>
Uninstall LibreOffice using the command line below to save more space[1].</p>

```
sudo apt-get purge libreoffice*

```
<p><b>Step 3 : </b>
The NVIDIA Jetson Nano Developer Kit has 4 GB of main memory. This may not enough memory for running many of the large deep learning models, or compiling very large programs. Let’s fix that! We are going to install a swapfile[2]. 
For this, run the following command lines sequentially.</p>

```
git clone https://github.com/JetsonHacksNano/installSwapfile.git

```

```

cd installSwapfile

```

```

./installSwapfile.sh

```

<p><b>Step 4 : </b>You can now start Opencv installation. To do this, first run the following command lines sequentially. This can take a long time. Don't worry.</p>

```
git clone https://github.com/JetsonHacksNano/buildOpenCV.git

```

```
cd buildOpenCV/

```

```
./buildOpenCV.sh |& tee openCV_build.log

```


<p><b>Step 5 : </b>Opencv installation is complete. You should now test whether the installation was successful or not. To do this, make sure you are in the buildOpenCV directory. Then run the following command lines sequentially.</p>

```
python

```

```
import cv2

```

```
print cv2.__version__

```

```
print cv2.getBuildInformation()

```
<p>If you haven't received an error message, congratulations! Your setup has been successfully completed.<p>

<b>REFERENCES</b>

<p>[1] https://www.pyimagesearch.com/2020/03/25/how-to-configure-your-nvidia-jetson-nano-for-computer-vision-and-deep-learning/</p>
<p>[2] https://www.youtube.com/watch?v=tFGZjVUR_Ck</p>





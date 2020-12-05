<h1><b>NVIDIA JETSON NANO OPENCV + CUDA</b></h1>

<p>Bu bölüm, NVIDIA Jetson Nano Geliştirici Kitinde CUDA desteğiyle OpenCV'nin nasıl kurulup kullanılacağını adım adım açıklayacaktır..</p>

<img src="https://github.com/MERVEAKCAKAYA/ComparisonImages/blob/main/A.png?raw=true">
<br></br>

<p>Adımlara başlamadan önce, L4T 32.2.1 / JetPack 4.2.2'nin kurulu olduğundan ve tüm bağlantılarınızı doğru şekilde yaptığınızdan emin olun.</p>

<p><b>Adım 1 : </b>
Terminali açınız.</p>

<p><b>Adım 2 : </b>
Daha fazla alan kazanmak için LibreOffice'i aşağıdaki komut satırını kullanarak kaldırın[1].</p>

```
sudo apt-get purge libreoffice*

```
<p><b>Adım 3 : </b>
NVIDIA Jetson Nano Geliştirici Kiti 4 GB ana belleğe sahiptir. Bu, büyük derin öğrenme modellerinin çoğunu çalıştırmak veya çok büyük programları derlemek için yeterli bellek olmayabilir. Bunu düzeltelim! Bir takas dosyası  kuracağız[2]. Bunun için aşağıdaki komut satırlarını sırayla çalıştırın.</p>

```
git clone https://github.com/JetsonHacksNano/installSwapfile.git

```

```

cd installSwapfile

```

```

./installSwapfile.sh

```

<p><b>Adım 4 : </b>Artık Opencv kurulumuna başlayabilirsiniz. Bunu yapmak için önce aşağıdaki komut satırlarını sırayla çalıştırın. Bu uzun zaman alabilir. Endişelenmeyin.</p>

```
git clone https://github.com/JetsonHacksNano/buildOpenCV.git

```

```
cd buildOpenCV/

```

```
./buildOpenCV.sh |& tee openCV_build.log

```


<p><b>Adım 5 : </b>Opencv kurulumu tamamlandı. Şimdi kurulumun başarılı olup olmadığını test etmelisiniz. Bunu yapmak için, buildOpenCV dizininde olduğunuzdan emin olun. Ardından aşağıdaki komut satırlarını sırayla çalıştırın.</p>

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
<p>Bir hata mesajı almadıysanız, tebrikler! Kurulumunuz başarıyla tamamlandı.<p>

<b>KAYNAKÇA</b>

<p>[1] https://www.pyimagesearch.com/2020/03/25/how-to-configure-your-nvidia-jetson-nano-for-computer-vision-and-deep-learning/</p>
<p>[2] https://www.youtube.com/watch?v=tFGZjVUR_Ck</p>




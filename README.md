🧠 OpenCV-Python Basics
📸 Temel Görüntü İşleme Uygulamaları (Flip & Crop)

Bu Jupyter Notebook, Python ve OpenCV kullanarak dijital görüntüler üzerinde yapılan temel işlemleri öğretmek amacıyla hazırlanmıştır.
Görüntüleri çevirme (flip) ve kırpma (crop) işlemleri üzerinde durulmuş, ayrıca kullanıcıların bu işlemleri manuel olarak kendi fonksiyonlarıyla gerçekleştirmeleri hedeflenmiştir.

🧩 İçerik Başlıkları

Flip (Görüntü Çevirme)

cv2.flip() fonksiyonu ile görüntüleri yatay, dikey veya her iki eksende çevirmek

Kullanım şekilleri:

cv2.flip(img, 0) → Dikey çevirme

cv2.flip(img, 1) → Yatay çevirme

cv2.flip(img, -1) → Hem yatay hem dikey çevirme

Kendi Flip Fonksiyonunu Yazma:
OpenCV fonksiyonu kullanmadan manuel olarak flip işlemi gerçekleştirilmiştir.

Cropping (Görüntü Kırpma)

Görüntünün yalnızca belirli bir kısmını (örneğin son %25’lik bölümü) gösterme

Piksel indeksleri üzerinden kesit alma işlemi

image[row_start:row_end, col_start:col_end] yapısının kullanımı

🛠️ Kullanılan Teknolojiler

Python 3.x

OpenCV (cv2)

NumPy

🚀 Çalıştırma

Gerekli kütüphaneleri kurun:

pip install opencv-python numpy


Notebook dosyasını açın:

jupyter notebook OpenCV-Python-Basics.ipynb


Hücreleri sırayla çalıştırarak görüntülerin nasıl çevrildiğini ve kırpıldığını gözlemleyin.

🎯 Öğrenme Hedefleri

OpenCV’nin temel görüntü işleme fonksiyonlarını anlamak

Flip (ayna yansıması) ve Cropping (kırpma) işlemlerinin mantığını kavramak

Bu işlemleri kendi Python fonksiyonlarımızla uygulayabilmek

📷 Örnek Uygulama Görselleri (İsteğe Bağlı)
İşlem	Açıklama
cv2.flip(img, 1)	Görüntü yatay eksende çevrilir (ayna etkisi).
Cropping	Görüntünün belirli bir yüzdesi alınır, gereksiz kısımlar kırpılır.
🧠 Not

Bu notebook, OpenCV’ye yeni başlayanlar için görüntülerin temel manipülasyonlarını anlamayı kolaylaştırmak amacıyla hazırlanmıştır.
İleri düzey konular (blur, edge detection, morphology vb.) sonraki haftalarda ele alınabilir.

# kiyafet-cnn-yolov8
# Kıyafet Tespiti ve Sınıflandırma (YOLOv8 + CNN)

Bu proje, **YOLOv8** tabanlı nesne tespiti/bölge kırpma ile özel bir **Evrişimsel Sinir Ağı (CNN - `model_20`)** mimarisini birleştirerek kıyafet kategorilerini sınıflandırmayı amaçlar. Notebook, harici görsel dosyası yüklemeye gerek kalmadan **Fashion MNIST** veri setiyle kendi kendine çalışacak şekilde yapılandırılmıştır.

## Proje Mimarisi

1. **Tespit ve Bölge Kırpma (YOLOv8):** Hazır `yolov8n.pt` ağırlıkları kullanılarak giriş görüntüsü üzerinde tespit adımı çalıştırılır ve tespit edilen bölgeler (`xyxy` koordinatları) kırpılır.
2. **Kategori Sınıflandırma (`model_20` CNN):** Kırpılan bölgeler gri tonlamaya çevrilip `28x28` boyutuna ve `[0, 1]` aralığına normalize edildikten sonra eğitilmiş CNN (`model_20`) ile sınıflandırılır.
3. **Taşınabilir Test Akışı:** Harici dosya bağımlılığı olmadan `fashion_mnist.load_data()` üzerinden alınan örnekler yeniden boyutlandırılarak akış uçtan uca test edilir.

## Kullanılan Teknolojiler

* **Python**
* **Ultralytics YOLOv8** (`ultralytics`)
* **TensorFlow / Keras** (`model_20`, Fashion MNIST)
* **OpenCV** (`cv2`) & **NumPy** & **Matplotlib**
* **Google Colab** (T4 GPU uyumlu)

## Kurulum ve Çalıştırma

1. Depoyu bilgisayarınıza indirin veya Google Colab'da `.ipynb` dosyasını açın.
2. Colab kullanıyorsanız **Çalışma zamanı -> Çalışma zamanı türünü değiştir** menüsünden **T4 GPU** seçin.
3. Gerekli `ultralytics` paketinin kurulu olduğundan emin olun ve hücreleri sırayla (veya **Çalışma zamanı -> Tümünü çalıştır** ile) çalıştırın.

## Notlar

* Dışarıdan özel bir görsel yüklemek isterseniz ilgili hücredeki görsel yolu değişkenini kendi dosya adınızla güncelleyebilirsiniz.
* Yeni Keras sürümlerinde `Sequential` modellerde ilk katman olarak `layers.Input(shape=...)` kullanılması önerilir; uyarı (`UserWarning`) mesajları modelin çalışmasını engellemez.

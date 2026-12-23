# SoundBuff

SoundBuff, Windows için ses düzeyi, mikrofon ve kayıt denetimlerini bir araya getirir. Uygulamaları ayrı ses çıkışlarına yönlendirebilir, ses ve mikrofon kaynaklarını aynı kayda ekleyebilirsiniz.

## İndirme ve güncelleme

[Windows uygulamasını indir](https://github.com/AygnAyx/SoundBuff-Releases/releases/latest/download/SoundBuff.exe) · [Chrome uzantısını indir](https://github.com/AygnAyx/SoundBuff-Releases/releases/download/v1.3.0/SoundBuff-Chrome-0.4.0.zip) · [Sürüm notları](https://github.com/AygnAyx/SoundBuff-Releases/releases/latest)

Windows x64 ve .NET Framework 4.8 gerekir. İlk kullanımda SoundBuff.exe dosyasını çalıştırın. %100 üzerinde ses yükseltme ve çıkış filtreleri için ilgili aygıtta Equalizer APO etkin olmalıdır.

**Ayarlar → Uygulama → Güncellemeler** satırındaki **Denetle** düğmesi GitHub üzerinden son kararlı sürümü sorgular. GitHub hesabı gerekmez. Denetim yalnızca düğmeye bastığınızda çalışır. Yeni sürüm varsa **Sürümü aç** ile GitHub indirme sayfasına gidin.

Güncellemek için devam eden kaydınızı kaydedin, sistem tepsisindeki SoundBuff menüsünden **Çıkış** seçeneğini kullanın ve eski EXE dosyasını indirdiğiniz sürümle değiştirin. Kullanıcı ayarları ayrı saklanır.

[Kaynak kodu](https://github.com/AygnAyx/SoundBuff) · [Git geçmişi](https://github.com/AygnAyx/SoundBuff/commits/main/)

## Chrome uzantısı

Chrome 116 ve üzerinde sekme düzeylerini ayrı ayarlayabilir, site ayarlarını hatırlayabilir, ekolayzır ve efekt kullanabilir, sekme seslerini mikrofonla birlikte kaydedebilirsiniz. Windows uygulaması isteğe bağlıdır.

Windows’ta **Ayarlar → Uygulama → Bağlantılar** altında **Uzantıyı indir ve kurulumu hazırla** düğmesine basın. Windows kullanmıyorsanız ZIP arşivini indirip kalıcı bir klasöre çıkarın. Chrome’da `chrome://extensions` sayfasından **Geliştirici modu → Paketlenmemiş öğe yükle** ile `manifest.json` içeren klasörü seçin. Mevcut uzantıyı güncellemek için kayıtları bitirin, aynı klasördeki dosyaları yenileyin ve uzantı kartındaki yenile düğmesine basın.

İki uygulama açıkken otomatik bağlanırlar. Bir sekmeyi bağlamak için o sekmede SoundBuff’ı açın. Windows’ta **Uygulamalar → Google Chrome** kartından bağlı sekmeleri yönetin. Chrome’da **Ayarlar → Bağlantılar** bölümünden eşitlemeyi kapatabilirsiniz. Android uygulaması henüz yayımlanmadı.

[Chrome kaynak kodu ve kullanım kılavuzu](https://github.com/AygnAyx/SoundBuff/tree/main/chrome)

## Sistem gereksinimleri

- Windows x64, .NET Framework 4.8
- Çıkış yükseltmesi ve filtreler için [Equalizer APO](https://sourceforge.net/projects/equalizerapo/)
- Uygulama bazında ses yakalama ve kopyalama için Windows derlemesi 20348 veya üzeri

Bu depo Windows ve Chrome paketlerini barındırır. Windows mikrofon işlemcisinde kullanılan SpeexDSP lisansı uygulamanın içinde ve sürüm eklerinde yer alır.

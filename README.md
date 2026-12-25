# Dosya Röntgeni

Dava dosyasındaki kronolojiyi, çelişkileri, lehe ve aleyhe noktaları sayfa numarasıyla gösteren bir Claude skill'i (Claude'a belirli bir işi hep aynı yöntemle yaptıran talimat).

Ceza, hukuk, iş ve idare dosyalarında kullanılabilir.

## Ne çıkarır?

1. **Kronoloji:** Tarih sırasına göre olaylar, belge adı ve sayfa numarasıyla
2. **Çelişkiler:** Birbirini tutmayan beyan ve kayıtlar, yan yana
3. **Lehe noktalar:** Karşı tarafın değişen anlatımı ve belgeyle desteklenmeyen iddiaları
4. **Aleyhe noktalar:** Kendi tarafınızın beyan ve dilekçelerindeki tutarsızlıklar

Tanığa sorulabilecek soruları ve istenebilecek belgeleri de listeler.

![Örnek çelişki tablosu](ornek-tablo.png)

## Kurulum

1. Bu sayfadaki `dosya-rontgeni.zip` dosyasına tıklayıp indirin. ZIP dosyasını açmayın.
2. Claude'da sol menüden **Plugins** sayfasını açın.
3. **Add**, ardından **Upload plugin** seçeneğiyle ZIP dosyasını yükleyin.
4. Kod çalıştırma (code execution) ayarının açık olduğundan emin olun.

Menü adları hesabınıza göre değişebilir. Güncel anlatım: [Claude yardım sayfası](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## Kullanım

Belgelerinizi sohbete yükleyin ve şunu yazın:

> Bu dosyanın röntgenini çek. Ceza dosyası, sanık müdafiiyim.

Dosya türünü ve sıfatınızı kendinize göre değiştirin. Örneğin "İş davası, davacı işçi vekiliyim" veya "İdare dosyası, davacı vekiliyim".

Önce `ornek-dosya.zip` içindeki uydurma ceza dosyasıyla deneyebilirsiniz.

## Müvekkil belgesi yüklemeden önce

1. Meslek sırrı yükümlülüğünüzü ve kişisel verilerin korunması kurallarını değerlendirin.
2. Claude hesabınızın gizlilik ayarlarını kontrol edin.
3. Gerekmeyen kimlik numarası, telefon ve adresleri belgeden çıkarın.
4. Emin değilseniz gerçek dosya yüklemeyin.

Bu değerlendirme belgeyi yükleyen kişiye aittir.

## Sınırları

1. Hukuki görüş vermez, avukatın incelemesinin yerine geçmez.
2. Çelişki kaçırabilir veya çelişki olmayan bir farkı çelişki sayabilir.
3. El yazılı ve kötü taranmış sayfaları yanlış okuyabilir.
4. UDF dosyalarında sayfa numarası yerine bölüm veya madde yazar.
5. Dilekçeye aktaracağınız her noktayı gösterilen sayfadan kontrol edin.

## Lisans

MIT lisansı: Ücretsiz kullanabilir, değiştirebilir ve paylaşabilirsiniz. Garanti verilmez. Ayrıntı `LICENSE` dosyasındadır.

Hazırlayan: Av. Muhammed Sarıkaya

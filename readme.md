# Restoran Web Sitesi (Menü, Teklifler ve İletişim)
## Proje Hakkında
Bu proje, bir restoran için menü, özel teklifler ve iletişim sayfalarından oluşan basit ve mobil uyumlu bir web sitesi tasarımıdır. Projenin ana amacı, çok sayfalı bir web sitesi oluşturmanın temel prensiplerini ve her sayfanın farklı içeriklere sahipken ortak bir stil dosyasını nasıl kullandığını göstermektir.

Tasarım, hem masaüstü hem de mobil cihazlarda sorunsuz bir deneyim sunacak şekilde oluşturulmuştur.
## Proje Yapısı
Proje, sayfaların birbirinden bağımsız ama stil olarak entegre bir şekilde çalışmasını sağlayan aşağıdaki dosya yapısına sahiptir:
* index.html: Restoranın menü sayfasını içerir.
* ozel_teklifler.html: Restoranın sunduğu özel teklifleri tanıtan sayfadır.
* iletisim.html: Restoranın iletişim bilgilerini ve bir iletişim formunu içerir.
* index.css: Tüm sayfalarda kullanılan genel stil kurallarını barındırır. Bu, ortak fontlar, renkler, başlık stilleri gibi temel tasarım öğelerini içerir.
* ozel_teklifler.css: ozel_teklifler.html sayfasına özel stil kurallarını (örneğin, o sayfadaki kutuların yerleşimi) içerir.
* iletisim.css: iletisim.html sayfasına özel stil kurallarını (örneğin, formun tasarımı) içerir.
Bu yapı sayesinde, her sayfada ortak bir görünüm korunurken, sayfa içeriğine özgü tasarımlar da kolayca yönetilebilir.
## Nasıl Çalıştırılır?
Bu web sitesini görüntülemek için Visual Studio Code (VS Code) ve Live Server uzantısını kullanmanız en pratik yöntemdir.

1. VS Code'u açın. Eğer Live Server uzantısı yüklü değilse, VS Code içindeki uzantılar bölümünden (Ctrl+Shift+X) aratarak yükleyin.
2. Proje klasörünü VS Code'da açın.
3. Sayfalardan herhangi birine (örneğin, index.html) sağ tıklayıp "Open with Live Server" seçeneğini seçin.
Bu adımların ardından tarayıcınız otomatik olarak açılacak ve projenin canlı halini görebileceksiniz. Sayfalar arasında gezinmek için sitenin içindeki linkleri kullanın. Mobil görünümü test etmek için tarayıcınızın geliştirici araçlarını (F12 tuşu) açabilirsiniz.
## Kazanımlar
Bu proje, aşağıdaki temel web geliştirme konularında pratik yapmanızı sağlar:
* Çok Sayfalı Yapı: Farklı HTML dosyalarını birbirine bağlayarak bütünlüklü bir web sitesi oluşturma.
* CSS Yönetimi: Ortak ve sayfaya özgü stilleri farklı CSS dosyalarında düzenleme.
* Menü ve Gezinme: Sayfalar arasında kolayca geçiş yapmayı sağlayan gezinme menüsü oluşturma.
* Mobil Uyumlu Tasarım (Responsive Design): Web sitesinin farklı cihazlarda sorunsuz çalışmasını sağlama.
* Form Oluşturma: Kullanıcı mail sistemine dahil etme.
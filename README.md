# Local File Fingerprint

A small, privacy-first file integrity utility for modern browsers. Calculate SHA-256 checksums and compare them with a known value without uploading the selected file.

**[English](#english) · [Türkçe](#türkçe)**

## English

### Quick start

1. Download this repository or clone it with Git.
2. In the project directory, run       `python3 -m http.server 8000 --bind 127.0.0.1`.
3. Open http://localhost:8000 in a modern browser.
4. Select a file (up to 64 MiB), calculate its SHA-256, and optionally enter a trusted checksum to compare.
5. Use **Run self-test** to check the empty input and `abc` SHA-256 vectors.

### Technical article: Privacy by architecture, not promises

A file-processing web application does not automatically need a file-processing server. Many deterministic transformations need only the bytes already available on the user's device. In a local-first design, the server delivers application assets while the browser performs the computation.

This implementation takes the simplest possible approach: the browser File API provides the chosen file, Web Crypto calculates its digest, and the interface compares hexadecimal strings. There is no upload endpoint, analytics integration, external dependency, or remote hashing service. A restrictive Content Security Policy additionally denies network connections and resource loading. Opening an external link is a separate user action.

The architecture has practical trade-offs. Web Crypto requires a secure context; HTTPS or localhost is recommended. Its digest operation takes the entire input as a buffer, so processing arbitrarily large files could exhaust memory. The 64 MiB limit makes that boundary explicit. A future streaming implementation should use a carefully audited incremental hash library and verify equivalence against standard test vectors.

Security guarantees must be stated accurately. A matching SHA-256 value shows that the calculated digest matches a supplied digest; it is not proof of authorship, authenticity, or malware safety. Obtain the expected digest from a trusted channel. Local processing also cannot protect against a compromised browser, operating system, or modified application code.

### Design checklist

- Keep data on the device unless remote processing is necessary and explicitly disclosed.
- Minimize dependencies and avoid unnecessary network permissions.
- Publish limitations, inputs, and reproducible verification steps.
- Use known hash vectors and test file sizes, including empty files and the maximum supported size.
- Treat accessibility and failure messages as part of the product, not an afterthought.

## Türkçe

### Kullanım

1. Depoyu indirin veya Git ile klonlayın.
2. Proje dizininde `python3 -m http.server 8000 --bind 127.0.0.1` komutunu çalıştırın.
3. Tarayıcıda http://localhost:8000 adresini açın.
4. En fazla 64 MiB boyutunda bir dosya seçin; SHA-256 değerini hesaplayın ve varsa güvenilir kaynaktan aldığınız sağlama toplamıyla karşılaştırın.
5. Yerleşik **Run self-test** düğmesiyle iki bilinen test vektörünü doğrulayın.

### Teknik makale: Gizlilik bir vaat değil, mimari karardır

Dosya işleyen her web uygulaması, dosyayı bir sunucuya göndermek zorunda değildir. Belirli dönüşümler kullanıcının cihazındaki verilerle gerçekleştirilebilir. Bu mimaride sunucu uygulama dosyalarını sunar; hesaplama tarayıcıya aittir.

Bu proje File API üzerinden seçilen dosyanın baytlarını okur ve Web Crypto API ile SHA-256 özeti üretir. Harici bağımlılık, analiz kodu veya dosya yükleme uç noktası yoktur. İçerik Güvenlik Politikası ağ bağlantılarını ve dış kaynak yüklemelerini engelleyecek biçimde sınırlandırılmıştır.

Bu yaklaşımın da sınırları vardır. Web Crypto güvenli bağlam gerektirir. Özet işlemi bütün girdiyi belleğe aldığından bu sürüm 64 MiB ile sınırlıdır. Daha büyük dosyalar için ileride artımlı hesaplama ve standart test vektörleriyle doğrulama düşünülmelidir.

SHA-256 eşleşmesi, beklenen değerle hesaplanan değerin aynı olduğunu gösterir. Tek başına dosyanın güvenli olduğunu veya kim tarafından üretildiğini kanıtlamaz. Beklenen özet güvenilir bir kanaldan alınmalıdır. Yerel işlem, güvenliği ihlal edilmiş işletim sistemi veya tarayıcıya karşı koruma garantisi değildir.

## License

MIT — see [LICENSE](LICENSE).

## Project maintainer / Proje sahibi

**Murat Sönmez · Toolivoz founder / Toolivoz kurucusu**

- [GitHub — muroo09](https://github.com/muroo09)
- [Toolivoz](https://toolivoz.com)

Contributions and reproducible bug reports are welcome.

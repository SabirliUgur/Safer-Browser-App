# Changelog

Səfər Browser buraxılış tarixçəsi.

## [v0.1.9.0] - 2026-12-31
- Səfər Labs daxili Tor (yalnız gizli vərəqlər), SSL/yükləmə xəta səhifələri, şifrə anbarı, avtomatik doldurma, P2P və gizlilik sərtləşdirmələri

  Ayarlarda default sönülü olan Səfər Labs bölməsi altında əlavə tətbiq tələb etməyən daxili Tor marşrutlaşdırması əlavə edildi: yalnız gizli vərəqlərdə işləyir, qoşulma hazır olmadıqda iki qatlı fail-closed qoruma tətbiq edir, DNS sorğularını proksi üzərindən göndərir, .onion keçidlərini gizli + Tor vərəqinə yönləndirir və gizli + Tor rejimində uzaq axtarış təkliflərini dayandırır. Bundan əlavə sertifikat və yükləmə xətaları üçün lokalizasiya olunmuş xəta səhifələri, avtomatik doldurma və şifrə anbarı üçün HTTPS/domen/form-action/Master Password/rate-limit qorumaları, həssas buferin avtomatik təmizlənməsi, 600.000 iterasiyalı .safervault şifrələməsi, P2P və PWA mənşə qoruyucuları, gizli vərəqdə media bildirişlərinin maskalanması, SSRF DNS qoruması və reklam identifikatoru icazələrinin manifestdən silinməsi həyata keçirildi.

## [v0.1.8.0] - 2026-12-30
- Ana ekran axtarış çubuğu və quraşdırılmış veb tətbiqlər vidcetləri, sistem brauzer və axtarış kateqoriyası qeydiyyatı, daxili keçidlərin cari vərəqdə açılması

  Quraşdırılmış veb tətbiqləri ana ekrandan birbaşa açmaq üçün siyahı vidceti əlavə edildi və tətbiq quraşdırılıb-silindikdə siyahının avtomatik yenilənməsi təmin olundu. Axtarış çubuğu vidcetindən həm ünvan sətrinə sürətli fokuslanma, həm də səsli axtarış dəstəyi əlavə edildi. Brauzer sistemin brauzer və veb axtarış siyahısında tanınması üçün qeydiyyata alındı, standart veb keçidləri isə cari vərəqdə açılacaq şəkildə tənzimləndi.

## [v0.1.7.0] - 2026-12-28
- Alt panel jestləri, sayt üzrə qaranlıq rejim istisnası, Klassik/Yeni qaranlıq rejim seçimi, canlı status göstəricisi, deklarativ OTA adapter yeniləməsi və SHA-256 bütövlük yoxlanışlı daxili endirmə meneceri

  Ünvan sətrini sola/sağa sürüşdürməklə qonşu vərəqlərə sürətli keçid və yuxarı sürüşdürməklə Vərəqlər Şəbəkəsini açmaq əlavə edildi.
  Ünvan sətri qalxan menyusunda aktiv sayt üçün Ağıllı Qaranlıq Rejim açarı və canlı rejim statusu (`native` / `fallback` / `classic`) göstərilir.
  Veb qaranlıq rejim Ayarlarda `Klassik` və `Yeni` (saytın öz qaranlıq rejimini üstün tutan, gündüz rejimində avtomatik qayıdan və gündəlik avtomatik OTA adapter yeniləməsi olan) olaraq iki üsula ayrıldı.
  Daxili Endirmə Menecerinə axtarış, kateqoriya filtrləri, endirməni ləğv etmə/yenidən cəhd və diskdəki faylı canlı yoxlayan SHA-256 bütövlük doğrulaması əlavə edildi.

## [v0.1.6.5] - 2026-12-27
- Yeni ünvan sətri dizaynı, avtomatik PWA aşkarlanması və keçid düyməsi, yerli proqram açma ikonu, zoom vərəq animasiyaları

  - **Ünvan sətri yenidən dizaynı:** Baxış rejimində əlfəcin ulduzu, təhlükəsizlik kilid işarəsi, mərkəzdə yalnız sadə domen və yeniləmə düyməsi; domenə toxunduqda tam URL avtomatik seçilir, axtarış mühərriki seçicisi, kopyalama və təmizləmə düymələri açılır.
  - **PWA və yerli proqram inteqrasiyası:** HTTPS saytlarda avtomatik manifest aşkarlanması (`↓`), minimalist təsdiq dialoqu, yalnız sistem təsdiqindən sonra yadda saxlama, quraşdırılmış PWA saytlarında ünvan sətrində `→]` keçid düyməsi, silmə təsdiqi + sistem qısa yolunun deaktiv edilməsi və quraşdırılmış yerli Android proqramlarının ikonu ilə birbaşa açılış.
  - **Vərəqlər və animasiyalar:** zoom effektli vərəq keçid animasiyaları, canlı səhifə önizləmə şəkilləri, sağa-sola sürüşdürərək vərəq bağlama və alt vərəq düyməsinə basıb saxladıqda yeni normal/gizli vərəq açılışı.

## [v0.1.6.0] - 2026-12-26
- Sıfır-serverli .safervault fayl sinxronizasiyası, lokal Wi-Fi / QR P2P mübadiləsi, əlfəcinlər və şəffaf .xpi eklenti icazələri

  - Bulud asılılığı olmadan AES-256-GCM şifrəli .safervault faylı (yerli və ya buludla sinxronlaşdırılan qovluqlar) ilə əlfəcinlərin, ayarların və şifrə anbarının avtomatik sinxronizasiyası
  - Eyni Wi-Fi şəbəkəsində efemer ECDH-P256 + AES-256-GCM kanalı, 6 rəqəmli SAS təsdiqi və QR kod ilə ani P2P məlumat ötürülməsi
  - Room əsaslı Əlfəcinlər ekranı və menyudan bir toxunuşla əlfəcinə əlavə/sil imkanı
  - Xarici .xpi eklentiləri quraşdırılarkən və idarə edilərkən risk səviyyəli, mənbə göstəricili şəffaf icazə təqdimatı

## [v0.1.5.0] - 2026-12-25
- Oflayn blok oyunu səhifəsi, xəbər axışı oflayn bildirişi, onlayn eklenti kataloqu və məxfilik təkmilləşdirmələri

  Zümrüd temalı oflayn blok oyunu (`↺` və `↻` döndürmə düymələri, sürüşdürmə/toxunma jestləri, səs effektləri), oflayn xəbər kartı və status zolağı, `Eklentiler` bölməsində onlayn eklenti kataloquna yönləndirmə və birbaşa `.xpi` quraşdırılması, Safe Browsing tam bayraqları + istifadəçi açarı, `Çıxışda təmizlə` təsdiq dialoqu, çerez banneri scroll-kilidi açılması, `@@||` / domen-əsaslı filtr qaydaları və `Etkinlik → Tarama Verileri` sayt üzrə `clearDataFromHost` təmizləməsi əlavə olundu.

## [v0.1.4.9] - 2026-12-25
- Rəsmi RSS/Atom lentləri ilə 9 bölgəli xəbər axışı, sonsuz sürüşdürmə, yuxarı qayıt düyməsi, 3 nöqtəli menyu və Google AdMob Native reklam / UMP razılıq inteqrasiyası

  Başlanğıc səhifəsinə 9 bölgə (AZ, TR, Global, DE, ES, FR, IT, PL, RU) üzrə rəsmi RSS xəbər axışı, 12-lik səhifələmə ilə sonsuz axış, sağ-aşağıda yuxarı qayıt düyməsi və sağ-üstdə təmiz 3 nöqtəli menyu əlavə edildi. Gizli vərəqlərdə xəbər axışı və reklamlar tam gizlədilir; Google AdMob Native reklam kartları yalnız açıq başlanğıc səhifəsindəki xəbər axışında 20 dəqiqəlik yeniləmə və UMP razılığı ilə işləyir.

## [v0.1.4.8] - 2026-12-25
- Səhifədaxili tərcümə GeckoView mühərrikinə keçirildi, hədəf dil seçimi əlavə edildi, dondurma və işləməyən səhifələr problemi aradan qaldırıldı

  Tərcümə artıq xarici veb tərcümə proksisi ilə deyil, cihazdaxili mühərriklə aparılır: səhifə öz skriptlərini və düzümünü saxlayır, hədəf dil siyahıdan seçilir və "Orijinalı göstər" ilə geri qayıtmaq mümkündür. Buraxılış skripti də sırf ASCII-yə keçirildi, nəşr olunan mətn geri oxunub yoxlanılır və -DryRun rejimi əlavə edildi.

## [v0.1.4.7] - 2026-12-25
- Sayt icazə dialoqu (kamera/mikrofon/lokasiya), Android runtime icazə körpüsü, çıxışda məlumat təmizləmə, DoH düzəlişləri (Cloudflare/Quad9), 6 dildə 101 çatışmayan açar tamamlandı

## [v0.1.4.6] - 2026-12-24
- GeckoView 162 upgrade, Shield 3.0 (enhanced ad-blocking coverage), crash-tracker & banner blocking, De-AMP and tracking redirect bypass, Content Filtering subscriptions, opt-in social media embed blocking, external .xpi consent/settings/popup controls, PWA security hardening, IME viewport fix, and experimental DoH in Privacy & Security.

## [v0.1.4.5] - 2026-12-21
- Fayl endirmə meneceri (MediaStore və SAF xüsusi qovluq seçimi), daxili PDF oxuyucu, Etkinlik bölməsində yeni İndirilenler altparametri (ayarlar, quraşdırılmış veb tətbiqlər və son 30 günün faylları), 30 günlük veb keçmiş, sabit ölçülü/hizalı menyu və popuplar, axtarış mühərriklərinin orijinal loqoları və yanıb-sönməyən parallaks keçid animasiyaları.

## [v0.1.4.4] - 2026-12-20
- Material 3 keçid və toxunma animasiyaları, Android Audio Focus idarəetməsi, digər tətbiqlərlə paralel media seçimi və bildiriş panelində media örtük şəkli (artwork) dəstəyi əlavə edildi.

## [v0.1.4.3] - 2026-12-19
- Qısa video axınlarında dinamik alt panelin titrəməsi və sabit alt menyuların sürüşməsi aradan qaldırıldı; sürüşdürülə bilən sağ menyunun hizalanması yeniləndi; Ayarlar bölməsində 3 altparametrdən ibarət Etkinlik (Keçmiş, Sayt İcazələri, Baxış Məlumatları) əlavə edildi; klaviatura üstü avtodoldurma, əlifba sırası ilə şifrə siyahısı, güclü şifrə generatoru, CSV/JSON idxalı və çoxüsullu Səfər Vault doğrulaması (biometrik, cihaz kilidi və daxili usta şifrə + bərpa kodu) əlavə olundu.

## [v0.1.4.2] - 2026-12-17
- Yeni tab/pəncərə (target=_blank) və xarici sxem bağlantı keçidləri düzəldildi (xəbər portalları, sosial şəbəkə profilləri və s.); sosial şəbəkələrdə mobil görünüş, üfüqi sürüşmə və qaranlıq temada ağ fon yanıb-sönməsi aradan qaldırıldı; ensiklopediya və açıq temalı saytlarda qaranlıq tema ağ kart problemi həll edildi; Kaydırmada Alt Çubuğu Gizle, Yumuşak Kaydırma, Okuma Modu, Bul, Çeviri, Sayfayı Yakala (yalnız veb səhifə) və Yazdır / PDF funksiyaları işlək edildi; sağ menyu yenidən düzənləndi, təkrarlanan daxili UserScript-lər təmizlənərək Kalkan/menyu ilə birləşdirildi və Eklentiler bölməsinə uyğunluq xəbərdarlığı (9 dildə) əlavə edildi.

## [v0.1.4.1] - 2026-12-17
- Axtarış çubuğunda dinamik axtarış mühərriki seçicisi, kompakt domen görünüşü (toxunduqda tam URL avtomatik seçilir), bildirim panelində tam media idarəetməsi (əvvəlki/növbəti və irəliləmə çubuğu), qorunan DRM məzmun dəstəyi və daxili ağıllı qaranlıq rejim inteqrasiyası.

## [v0.1.4.0] - 2026-12-16
- Arxa planda fasiləsiz video və audio oynatma, 3 qatlı daxili reklam və izləyici qalxanı (Güvənlik Qalxanı 2.0) və 3 qatlı buraxılış/yeniləyici qoruması

## [v0.1.3.9] - 2026-12-15
- Tətbiqdaxili yeniləmə versiya uyğunsuzluğu (sonsuz yeniləmə döngüsü) aradan qaldırıldı, release skriptinə versiya yoxlaması əlavə edildi, onlayn hüquqi məlumat səhifələri (İstifadə Şərtləri və Məxfilik Siyasəti) düzəldildi və debug build-lərdə x86_64 emulator dəstəyi təmin edildi.

## [v0.1.3.7] - 2026-12-15
- Azərbaycan dili başda olmaqla bütün 9 dildə menyu və parametrlər başlıqları yeniləndi, alt səhifə başlıqları əsas bölmə adları ilə uyğunlaşdırıldı və axtarış parametrlərinə canlı veb ünvan və mövzu tövsiyələri göstərən "Trend axtarış" funksiyası əlavə edildi.

## [v0.1.3.6] - 2026-12-15
- Klaviatura açılıb-bağlanarkən səhifənin aşağı-yuxarı tərpənməsi aradan qaldırıldı, Veb videolar tam ekranda avtomatik üfüqi (landscape) rejimə keçirildi, proqram menyusuna 'Kompüter görünümü' əlavə edildi.

## [v0.1.3.5] - 2026-12-14
- Klaviatura alt mesaj qutusunu örtməsi düzəldildi (veb mesajlaşma və söhbət sahələrində), tam ekran video və avtomatik üfüqi dönmə əlavə edildi, sistem şrift miqyası dəstəyi aktivləşdirildi.

## [v0.1.3.4] - 2026-12-14
- Tam Zümrüd dizayn yeniləməsi (Açıq və AMOLED Qaranlıq tema), bütün səhifə və konturlu ikonların yenilənməsi, sağdan açılan popover menyu, redaktə edilə bilən real veb qısayolları və yeni Parametrlər mərkəzi.

## [v0.1.3.3] - 2026-12-14
- Klaviatura açılıb-bağlanarkən veb səhifələrin yuxarı-aşağı yırğalanması və klaviaturanın atılıb-düşməsi aradan qaldırıldı; Kompüter rejimi (Desktop Site) üçün viewportMode + keşsiz yeniləmə + m./mobile. yönləndirməsi düzəldildi (sosial şəbəkə, axtarış və ensiklopediya saytları).

## [v0.1.3.2] - 2026-12-14
- Açıq temalı veb-saytlar (ensiklopediya, axtarış və xəbər saytları) üçün sürətli BFS qaranlıq rejim mühərriki və şəkillərin rəngini pozmadan parlaqlıq yumşaldılması

## [v0.1.3.1] - 2026-12-13
- Veb mesajlaşma sahələrində klaviaturanın öz-özünə bağlanması probleminin aradan qaldırılması və yeni 3D Səfər tətbiq loqosunun inteqrasiyası

## [v0.1.3.0] - 2026-12-13
- APK ölçüsünün ~80 MB-a azaldılması (arm64-v8a), tətbiqdaxili avtomatik GitHub yeniləmə sistemi, qısa video axınlarında ikon və ekran ölçüsü düzəlişi, DM avtomatik klaviatura bloku

## [v0.1.2.0] - 2026-12-13
- Açıq temalı saytlar üçün tam qaranlıq rejim, gecə rejimində şəkil parlaqlığının azaldılması, veb mesajlaşma sahələrində avtomatik klaviatura bloku və naviqasiya çubuğu uyğunlaşdırılması

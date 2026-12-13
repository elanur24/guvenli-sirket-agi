# Güvenli Şirket Ağı Tasarımı (Cisco Packet Tracer)

Dört departmanı, bir web sunucusu ve internet bağlantısı olan küçük bir şirket için **segmentlere ayrılmış ve güvenliği sıkılaştırılmış** bir ağ tasarımı.

Departmanlar VLAN'larla birbirinden ayrıldı. Aralarındaki erişim ACL'lerle kısıtlandı. Web sunucusu ayrı bir **DMZ** bölgesine alındı. Ağ cihazlarına yalnızca IT departmanından **SSH** ile erişilebiliyor. Switch portları da **port security** ile korunuyor. Her güvenlik kuralı test edildi, sonuçlar ekran görüntüleriyle aşağıda.

**Kullanılan teknolojiler:** VLAN · 802.1Q trunk · Router-on-a-stick · VLSM · DHCP · NAT/PAT · Extended ve standart ACL · DMZ · SSHv2 · Port security · PortFast / BPDU Guard · DTP kapatma

---

## İçindekiler
1. [Senaryo](#1-senaryo)
2. [Topoloji](#2-topoloji)
3. [IP planı (VLSM)](#3-ip-planı-vlsm)
4. [Güvenlik politikası](#4-güvenlik-politikası)
5. [Uygulama](#5-uygulama)
6. [Testler ve sonuçlar](#6-testler-ve-sonuçlar)
7. [Karşılaşılan sorunlar ve çözümleri](#7-karşılaşılan-sorunlar-ve-çözümleri)
8. [Dosya yapısı ve çalıştırma](#8-dosya-yapısı-ve-çalıştırma)
9. [Geliştirme fikirleri](#9-geliştirme-fikirleri)

---

## 1. Senaryo

Şirkette **İK**, **Muhasebe**, **IT** ve **Misafir** olmak üzere dört kullanıcı grubu, dışarıya hizmet veren bir **web sunucusu** ve bir internet bağlantısı var. Hedefler:

- Bir departmandaki güvenlik ihlalinin diğerlerine yayılmasını engellemek (**segmentasyon**)
- Misafirlerin iç ağa hiç ulaşamaması
- Web sunucusu ele geçirilse bile saldırganın iç ağa geçememesi (**DMZ**)
- Ağ cihazlarının yalnızca yetkili kişilerce, şifreli bağlantıyla yönetilmesi
- Ağa izinsiz cihaz takılmasının engellenmesi

## 2. Topoloji

```
                         [DIS-PC] 198.51.100.10   (internet simülasyonu)
                             │
                           [ISP]  Cisco 2911
                             │ G0/0 ── G0/2   203.0.113.0/30
                           [R1]   Cisco 2911 ── G0/1 ── [DMZ-SW] ── [WEB-SUNUCU] 10.10.0.250
                             │ G0/0 (trunk, router-on-a-stick)
                             │ G0/1
                           [SW1]  Cisco 2960 ── G0/2 ══ trunk ══ G0/1 ── [SW2] Cisco 2960
                           │   │   │                                       │         │
                      Fa0/1 Fa0/2 Fa0/3                                   Fa0/1     Fa0/2
                        İK  MUH   IT                                   MİSAFİR-1  MİSAFİR-2
```

| Cihaz | Model | Görev |
|---|---|---|
| R1 | Cisco 2911 | VLAN'lar arası yönlendirme, DHCP, NAT, ACL |
| ISP | Cisco 2911 | İnternet servis sağlayıcısı simülasyonu |
| SW1, SW2 | Cisco 2960 | Erişim switch'leri |
| DMZ-SW | Cisco 2960 | DMZ switch'i |
| WEB-SUNUCU | Server | DMZ'deki web sunucusu |

## 3. IP planı (VLSM)

Tek bir `10.10.0.0/24` bloğu, her segmentin host ihtiyacına göre **büyükten küçüğe** bölündü. Blok boşluk kalmadan tamamen kullanıldı.

| VLAN | Segment | İhtiyaç | Ağ | Maske | Gateway | DHCP aralığı |
|---|---|---|---|---|---|---|
| 40 | Misafir | ~100 | 10.10.0.0/25 | 255.255.255.128 | 10.10.0.1 | .11 – .126 |
| 10 | İK | ~50 | 10.10.0.128/26 | 255.255.255.192 | 10.10.0.129 | .136 – .190 |
| 20 | Muhasebe | ~25 | 10.10.0.192/27 | 255.255.255.224 | 10.10.0.193 | .198 – .222 |
| 30 | IT | ~10 | 10.10.0.224/28 | 255.255.255.240 | 10.10.0.225 | .230 – .238 |
| 99 | Yönetim | ~5 | 10.10.0.240/29 | 255.255.255.248 | 10.10.0.241 | Sabit |
| — | DMZ | ~3 | 10.10.0.248/29 | 255.255.255.248 | 10.10.0.249 | Sabit |
| 999 | Kullanılmayan portlar | — | — | — | — | — |

Sabit adresler:

| Cihaz | Adres |
|---|---|
| SW1 yönetim (VLAN 99) | 10.10.0.242 |
| SW2 yönetim (VLAN 99) | 10.10.0.243 |
| WEB-SUNUCU | 10.10.0.250 |
| R1 ↔ ISP | 203.0.113.2 / .1 (/30) |
| DIS-PC | 198.51.100.10 |

WAN adresleri RFC 5737 dokümantasyon bloklarından seçildi.

## 4. Güvenlik politikası

| Kaynak → Hedef | İnternet | Web sunucusu | İK | Muhasebe | IT | Ağ cihazları (SSH) |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Misafir** | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **İK** | ✅ | ✅ sadece HTTP/HTTPS | — | ❌ | ❌ | ❌ |
| **Muhasebe** | ✅ | ✅ sadece HTTP/HTTPS | ❌ | — | ❌ | ❌ |
| **IT** | ✅ | ✅ | ✅ | ✅ | — | ✅ |
| **DMZ (sunucu)** | ✅ | — | ❌ | ❌ | ❌ | ❌ |

Ek önlemler:
- Yönetim yalnızca **SSHv2** ile yapılır, **Telnet kapalıdır**.
- Her erişim portuna **yalnızca tanınan bir cihaz** bağlanabilir.
- Kullanılmayan bütün portlar **kapatıldı** ve kullanılmayan VLAN 999'a alındı.

## 5. Uygulama

Bütün komutlar [`konfigurasyonlar/`](konfigurasyonlar/) klasöründe. Öne çıkan noktalar:

### Segmentasyon ve yönlendirme
- Her departman ayrı bir VLAN'da. SW1–SW2 ve SW1–R1 bağlantıları **802.1Q trunk**. Trunk'larda yalnızca kullanılan VLAN'lara izin veriliyor (`allowed vlan 10,20,30,40,99`).
- R1'de **router-on-a-stick**: Tek fiziksel port (G0/0) her VLAN için bir alt arayüze bölündü.
- **DHCP** R1 üzerinde çalışıyor. Gateway ve sabit cihazlar için her havuzun ilk adresleri ayrıldı.
- **NAT overload (PAT)**: Bütün iç ağ, internete R1'in tek dış adresiyle (203.0.113.2) çıkıyor.

### ACL tasarımı
ACL'ler her VLAN'ın alt arayüzüne **gelen (in)** yönde uygulandı. Böylece istenmeyen trafik ağa girer girmez kaynağına en yakın noktada düşürülüyor.

İki önemli tasarım kararı:
1. **DHCP izni:** Her ACL'nin ilk satırı `permit udp any any eq bootps`. Bu satır olmazsa ACL'nin sonundaki örtük `deny` PC'lerin IP almasını engeller.
2. **ACL'ler durumsuzdur (stateless).** IT'nin İK'ya attığı ping İK'ya ulaşır, ama İK'nın cevabı da İK'nın ACL'sinden geçmek zorundadır. Bu yüzden İK ve Muhasebe'den IT'ye yalnızca **cevaplara** izin verildi (`echo-reply` ve TCP `established`). Bu sayede IT bağlantı başlatabiliyor, İK ve Muhasebe başlatamıyor. DMZ ACL'si de aynı mantıkla yalnızca iç ağın başlattığı bağlantılara cevap verilmesine izin veriyor.

```
ip access-list extended IK_IN
 permit udp any any eq bootps                                           ! DHCP
 deny   ip  10.10.0.128 0.0.0.63 10.10.0.192 0.0.0.31                   ! Muhasebe yasak
 permit tcp 10.10.0.128 0.0.0.63 host 10.10.0.250 eq www                ! Web sunucusu: HTTP
 permit tcp 10.10.0.128 0.0.0.63 host 10.10.0.250 eq 443                ! Web sunucusu: HTTPS
 permit icmp 10.10.0.128 0.0.0.63 10.10.0.224 0.0.0.15 echo-reply       ! IT'ye cevap
 permit tcp 10.10.0.128 0.0.0.63 10.10.0.224 0.0.0.15 established       ! IT'ye cevap
 deny   ip  10.10.0.128 0.0.0.63 10.10.0.0 0.0.0.255                    ! Diğer iç ağlar yasak
 permit ip  10.10.0.128 0.0.0.63 any                                    ! İnternet
```

### Cihaz yönetimi
- `enable secret` ve yerel kullanıcı hesabı, `service password-encryption`
- RSA anahtarı (1024 bit), **SSH sürüm 2**
- VTY hatlarında `transport input ssh` (Telnet kapalı) ve `access-class` ile **yalnızca IT VLAN'ı**
- Uyarı banner'ı ve 15 dakikalık oturum zaman aşımı

### Switch güvenliği
- **Port security:** Her erişim portunda en fazla 1 MAC adresi (`sticky`), ihlalde port kapanıyor (`violation shutdown`).
- **PortFast + BPDU Guard:** PC portları hemen açılıyor. Bu portlara izinsiz bir switch takılırsa port kapanıyor.
- **Kullanılmayan portlar:** VLAN 999'a alındı ve `shutdown` ile kapatıldı.
- **DTP kapatıldı** (`switchport nonegotiate`): Trunk portlarında otomatik müzakere yok, bu da VLAN hopping saldırılarını zorlaştırıyor.

## 6. Testler ve sonuçlar

| # | Test | Beklenen | Sonuç |
|---|---|---|:-:|
| 1 | Misafir → İnternet | Erişebilir | ✅ |
| 2 | Misafir → Web sunucusu, İK | Engellenir | ✅ |
| 3 | İK → Muhasebe | Engellenir | ✅ |
| 4 | İK → Web sunucusu (ping) | Engellenir | ✅ |
| 5 | İK → Web sunucusu (HTTP) | Erişebilir | ✅ |
| 6 | Muhasebe → İK | Engellenir | ✅ |
| 7 | IT → İK, Muhasebe, sunucu | Erişebilir | ✅ |
| 8 | Sunucu (DMZ) → İK | Engellenir | ✅ |
| 9 | Sunucu (DMZ) → İnternet | Erişebilir | ✅ |
| 10 | IT → R1, SW1, SW2 (SSH) | Bağlanır | ✅ |
| 11 | IT → R1 (Telnet) | Reddedilir | ✅ |
| 12 | İK → R1 (SSH) | Engellenir | ✅ |
| 13 | Yabancı laptop, İK portuna takılıyor | Port kapanır | ✅ |

### Misafir izolasyonu (Test 1–2)
İnternet ✅ · Web sunucusu ve İK ❌ (`Destination host unreachable`: paket R1'deki ACL'de reddedildi)

![Misafir testi](ekran-goruntuleri/05-test-misafir.png)

### İK (Test 3–4)
Muhasebe ❌ · Web sunucusuna ping ❌ · İnternet ✅

![İK testi](ekran-goruntuleri/06-test-ik.png)

### Muhasebe (Test 6)
![Muhasebe testi](ekran-goruntuleri/07-test-muhasebe.png)

### IT her yere erişebiliyor (Test 7)
TTL değerinin 127 olması, paketlerin R1 üzerinden yönlendirildiğini gösteriyor.

![IT testi](ekran-goruntuleri/08-test-it.png)

### DMZ iç ağa bağlantı başlatamıyor (Test 8–9)
![DMZ testi](ekran-goruntuleri/09-test-dmz.png)

### ACL sayaçları
Her kuralın yanındaki `match` sayısı, testlerdeki paketlerin hangi kurala takıldığını gösteriyor. Örneğin İK'nın web isteği `eq www` satırından geçti (5 eşleşme), aynı sunucuya ping ise `deny` satırında düştü.

![ACL sayaçları](ekran-goruntuleri/10-acl-sayaclari.png)

### SSH (Test 10–12)
IT'den R1, SW1 ve SW2'ye SSH bağlantısı başarılı. Telnet bağlantısı açılır açılmaz kapatılıyor.

![SSH - IT](ekran-goruntuleri/11-ssh-it.png)

İK'dan SSH denemesi zaman aşımına uğruyor:

![SSH - İK engellendi](ekran-goruntuleri/12-ssh-ik-engellendi.png)

### Port security: saldırı simülasyonu (Test 13)
Öğrenilen MAC adresleri: Her port yalnızca kendi PC'sini tanıyor.

![Port security MAC tablosu](ekran-goruntuleri/13-port-security-mac.png)

İK-PC'nin kablosu çekilip yerine **SALDIRGAN** adlı bir laptop takıldı. Laptop IP alamadı:

![Saldırgan IP alamadı](ekran-goruntuleri/14-saldirgan-ip-alamadi.png)

Switch portu `err-disabled` durumuna aldı, yani port **kırmızı**:

![Saldırı anı topoloji](ekran-goruntuleri/01-topoloji-saldiri-ani.png)

Önce/sonra karşılaştırması: `Secure-up → Secure-shutdown`, ihlal sayısı `0 → 1`. Log kaydında saldırganın MAC adresi görülüyor:

![Port security ihlali](ekran-goruntuleri/15-port-security-ihlal.png)

```
%PM-4-ERR_DISABLE: psecure-violation error detected on Fa0/1, putting Fa0/1 in err-disable state.
%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address 00E0.A387.13B6 on port FastEthernet0/1.
```
Gerçek bir ortamda bu log bir SIEM'e gönderilip güvenlik ekibine alarm üretilebilir.

## 7. Karşılaşılan sorunlar ve çözümleri

Kurulum sırasında gerçek ağlarda da sık görülen sorunlarla karşılaşıldı ve bunlar `show` komutlarıyla teşhis edildi:

| Belirti | Teşhis | Çözüm |
|---|---|---|
| SW1–SW2 arasında ping yok, `NATIVE_VLAN_MISMATCH` uyarısı | CDP mesajı, switch'ler arası kablonun trunk portu yerine erişim portlarına (Fa0/1 ↔ Fa0/4) takıldığını gösterdi | Kablo G0/2 ↔ G0/1'e taşındı |
| PC'ler DHCP'den IP alamıyor | `show interfaces trunk` çıktısında G0/1 yok. `show cdp neighbors` R1'in Fa0/5'e bağlı olduğunu gösterdi | Kablo SW1 G0/1'e taşındı |
| Web sunucusuna ve internete erişim yok | Port etiketleri R1'in G0/1 ve G0/2 kablolarının ters takıldığını gösterdi | Kablolar yer değiştirildi |
| İK-PC Muhasebe IP'si (10.10.0.198) aldı | `ipconfig` ve DHCP kayıtları PC kablolarının yanlış portlarda olduğunu gösterdi | PC'ler planlanan portlara (Fa0/1–3) taşındı |
| Bir alt arayüzde IP yok | `show ip interface brief` çıktısında G0/0.30 "unassigned" | `encapsulation dot1Q` komutu `ip address`'ten önce yeniden girildi |

![CDP ile yanlış port tespiti](ekran-goruntuleri/16-sorun-cdp-yanlis-port.png)

**Çıkarılan ders:** Fiziksel katmandaki (kablo ve port) bir hata, üst katmanlarda DHCP ya da yönlendirme sorunu gibi görünebilir. `show cdp neighbors`, `show interfaces trunk` ve `show vlan brief` komutları sorunu birkaç saniyede gösterdi.

## 8. Dosya yapısı ve çalıştırma

```
├── guvenli-sirket-agi.pkt      # Packet Tracer dosyası
├── konfigurasyonlar/           # Her cihazın komutları
│   ├── R1.txt
│   ├── SW1.txt
│   ├── SW2.txt
│   ├── DMZ-SW.txt
│   └── ISP.txt
├── ekran-goruntuleri/          # Test sonuçları
└── README.md
```

**Açmak için:** Cisco Packet Tracer 8.x ile `guvenli-sirket-agi.pkt` dosyasını açın. Cihazların console girişi kullanıcı adı ve parola istiyor. Konfigürasyon dosyalarında parolalar yer tutucu olarak (`<ADMIN_PAROLASI>`) yazıldı.

## 9. Geliştirme fikirleri

- Trunk'larda **native VLAN**'ı kullanılmayan bir VLAN'a taşımak
- **Syslog** sunucusu ile logları merkezi olarak toplamak ve **NTP** ile zaman senkronizasyonu
- **AAA / RADIUS** ile merkezi kimlik doğrulama
- Web sunucusunu dışarıya **statik NAT / port yönlendirme** ile açmak
- **HSRP** ile yedekli gateway ve yedekli bağlantılar
- **DHCP snooping** ve **Dynamic ARP Inspection** ile sahte DHCP sunucusu ve ARP spoofing saldırılarına karşı koruma

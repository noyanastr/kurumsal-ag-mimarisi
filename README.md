# Kurumsal Çok Katlı Şirket Ağı Mimarisi — V1.0

**Sürüm:** `v1.0` (Çekirdek Ağ Altyapısı)  
**Ortam:** Cisco Packet Tracer  
**Kapsam:** 4 Kat | 7 Departman | 9 VLAN

Bu proje, **Hiyerarşik Yıldız Topolojisi (Star Topology)** üzerine kurulmuş 4 katlı bir kurumsal yerel alan ağı (LAN) tasarımıdır. `V1.0` sürümü, ağın çekirdek altyapısını eksiksiz olarak ayağa kaldırır Bu proje fiziksel anahtarlama katmanları, 802.1Q VLAN segmentasyonu, katmanlar arası yönlendirme, merkezi DHCP dağıtımı ve izole yönetim ağı içerir.

![Kurumsal Ağ Topolojisi v1.0](topology-3d-v1.png)

---

## V1.0 Kapsamında Yapılanlar 

* **Gerçek İstemci Sayısı:** 4 Katın ilk 3 katında kat başına 30 cihaz, 4. katında ise 3 cihaz kullanıldı. İzole ortamlarda ise toplam 5 cihaz kullanıldı. Departman ve katlarda bulunan cihazlara `sirket-agi-v1.pkt` adlı dosya üzerinden detaylıca ulaşabilirsiniz.
* **Hiyerarşik Anahtarlama Altyapısı:** 4 kattaki 7 adet Layer 2 erişim switch'i tek bir Layer 3 omurga switch (`SW-Core`) altında toplandı; sunucu odası ve IT yönetim trafiği son kullanıcı departmanlarından fiziksel ve mantıksal olarak ayrıldı.
* **VLAN Segmentasyonu ve Pruning:** `10.10.0.0/16` adresi 9 ayrı `/24` alt ağına bölündü. `SW-Core` ile kat switch'leri arasındaki 802.1Q Trunk hatlarında yalnızca ilgili departman VLAN'ı ve yönetim ağı (`VLAN 99`) geçecek şekilde filtreleme yapılarak gereksiz broadcast trafiği engellendi.
* **Katmanlar Arası Yönlendirme:** Temsili-FortiGate üzerinde 9 adet 802.1Q alt arayüzü (`Gi0/0.10` – `Gi0/0.100`) yapılandırılarak tüm departman, sunucu ve yönetim ağları arasında yönlendirme sağlandı.
* **Merkezi DHCP Dağıtımı:** 7 departman için router üzerinde ayrı DHCP havuzları oluşturuldu. Her alt ağın ilk 20 IP adresi (`10.10.X.1 – .20`) ağ geçidi ve sabit cihaz rezervasyonları için hariç tutuldu; tüm istemcilere otomatik olarak iç DNS sunucusu (`10.10.100.10`) atandı.
* **İzole Yönetim Ağı (`VLAN 99`):** Merkezi yönetim için tüm 8 switch üzerinde sabit yönetim arayüzleri (SVI: `10.10.99.2` ve `10.10.99.11 – .17`) ve varsayılan ağ geçidi (`10.10.99.1`) tanımlandı.
* **Erişim Portu Optimizasyonu:** Tüm istemci, sunucu ve IT yönetici portları statik `Access` moduna sabitlendi ve cihazların gecikme yaşamadan anında IP alabilmesi için `spanning-tree portfast` aktif edildi.
* **Uçtan Uca Doğrulama:** Tüm omurga bağlantılarında aktif `dot1q` trunk iletişimi (`show interfaces trunk`), 7 departmanın tamamında başarılı DHCP IP alımı, IT yönetim bilgisayarlarından switch'lere erişim ve departmanlardan iç sunuculara ICMP (ping) erişimi test edilip doğrulandı.
  
## V2.0 Hedefi

* **Güvenlik Duvarı ve Departman İzolasyonu:** Hedef ağ içinde başına buyruk olabilecek hareketleri kesmek ve her birimin yalnızca kendi yetkili olduğu alanlara ulaşmasını sağlamak. Bu sürümde temel hedef Temsili olan Fortigate aracını yapılandırmak.
* **V1 Güvenlik İzolasyonu Hakkında:** V1'de henüz güvenlik izolasyonunun uygulanmamaktadır
---


## Donanım Mimarisi

| Katman | Cihaz Adı | Model | Adet | Görev |
| :--- | :--- | :--- | :---: | :--- |
| **Ağ Geçidi (Gateway)** | `Temsili-FortiGate` | Cisco 2911 Router | 1 | Inter-VLAN Routing ve Merkezi DHCP Sunucusu |
| **Omurga (Core)** | `SW-Core` | Cisco Catalyst 3560-24PS | 1 | Merkez omurga dağıtımı, Sunucu ve IT Admin bağlantıları |
| **Erişim (Access)** | `SW-Kat1-A` – `SW-Kat4-A` | Cisco Catalyst 2960-24TT | 7 | Kat switch'leri (1–3. katlarda ikişer, 4. katta 1 adet) |
| **Sunucu Odası** | `Sunucu-AD-DNS`, `Sunucu-Dosya` | Server-PT | 2 | Kurum içi AD/DNS ve Dosya Sunucusu |
| **IT Yönetimi** | `IT-Admin-1` – `IT-Admin-3` | PC-PT | 3 | Ağ yönetimi iş istasyonları |

---

## VLAN ve IP Adresleme Planı

| VLAN ID | VLAN Adı | Departman / Görev | Switch / Konum | Alt Ağ (Subnet) | Ağ Geçidi (Gateway) | IP Dağıtım Yöntemi |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `PAZARLAMA` | Pazarlama | `SW-Kat1-A` (1. Kat Sol) | `10.10.10.0/24` | `10.10.10.1` | DHCP (`.21 – .254`) |
| **20** | `DESTEK` | Müşteri Destek | `SW-Kat1-B` (1. Kat Sağ) | `10.10.20.0/24` | `10.10.20.1` | DHCP (`.21 – .254`) |
| **30** | `AR_GE` | Ar-Ge | `SW-Kat2-A` (2. Kat Sol) | `10.10.30.0/24` | `10.10.30.1` | DHCP (`.21 – .254`) |
| **40** | `INSAN_KAYNAKLARI` | İnsan Kaynakları | `SW-Kat2-B` (2. Kat Sağ) | `10.10.40.0/24` | `10.10.40.1` | DHCP (`.21 – .254`) |
| **50** | `FINANS` | Finans | `SW-Kat3-A` (3. Kat Sol) | `10.10.50.0/24` | `10.10.50.1` | DHCP (`.21 – .254`) |
| **60** | `UST_YONETIM` | Üst Yönetim | `SW-Kat3-B` (3. Kat Sağ) | `10.10.60.0/24` | `10.10.60.1` | DHCP (`.21 – .254`) |
| **70** | `HUKUK` | Hukuk | `SW-Kat4-A` (4. Kat) | `10.10.70.0/24` | `10.10.70.1` | DHCP (`.21 – .254`) |
| **99** | `IT_MGMT` | IT Yönetimi | Tüm Switch'ler + 3 Admin PC | `10.10.99.0/24` | `10.10.99.1` | Sabit (`.2`, `.11–.17`, `.10/.20/.30`) |
| **100** | `SERVERS` | Sunucu Odası | `SW-Core` | `10.10.100.0/24` | `10.10.100.1` | Sabit (AD/DNS `.10`, Dosya `.11`) |

<p align="center">
	<img src="../images/network-technology.png" width="380" />
<p/>



<h1 style="font-size: 2.15rem">Linux Ağ Yönetimi (Network Management)</h1>



###### Son güncelleme: 09/2026

---

<a id="basa-don"></a>

**İçindekiler**

• [**ip komutu**](#ip)<br/>• [**ping komutu**](#ping)<br/>• [**ip sabitleme**](#static-ip)<br/>• [**ssh komutu**](#ssh)<br/>• [**wget komutu**](#wget)<br/>• [**DNS**](#dns)<br/>• 

---

# Ağ Yönetimi

Linux ağ yönetimi, sistemin ağ arayüzlerini (network interfaces), IP yapılandırmasını, yönlendirme (routing) ve bağlantı servislerini kontrol etme sürecidir. Hem statik hem dinamik (DHCP) ağ yapılandırmaları desteklenir.

## Adresleme

Linux ağlarında iletişim; **Katman 2 (MAC adresi)**, **Katman 3 (IPv4 (32 bit) / IPv6 (128 bit) adresi)** ve **Katman 4 (TCP / UDP portu)** üzerinden gerçekleşir.

- **MAC Adresi:** Ağ arayüz kartına (NIC) özgü 48 bitlik fiziksel adrestir (örneğin `00:1a:2b:3c:4d:5e`). Aynı yayın etki alanında (LAN) cihazlar arası çerçeve iletimi için kullanılır; ARP (Address Resolution Protocol) ile IP adresleriyle eşleştirilir.

- **IPv4 Adresi:** 32 bitlik adreslerdir; dört oktet halinde ondalık yazılır (örneğin `192.168.1.10`) ve **CIDR** / **Alt Ağ Maskesi** (örneğin `/24` veya `255.255.255.0`) ile ağ ve ana bilgisayar (host) kısımlarına ayrılır.

- **IPv6 Adresi:** 128 bitlik adreslerdir; sekiz adet 16 bitlik onaltılık (hex) bloktan oluşur (örneğin `2001:db8::1`).

- **Varsayılan Ağ Geçidi (Default Gateway):** Yerel alt ağ dışındaki (örneğin internetteki) ağlara giden paketlerin yönlendirildiği yönlendirici (router) IP adresidir.

---

## Özel IP’ler

**RFC 1918** standardına göre genel internette yönlendirilmeyen (non-routable), yerel ağlarda kullanılan özel IPv4 blokları şunlardır:

| CIDR Blok        | IP Aralığı                        | Tipik Kullanım Alanı                                       |
| :--------------- | :-------------------------------- | :--------------------------------------------------------- |
| `10.0.0.0/8`     | `10.0.0.0` – `10.255.255.255`     | Büyük kurumsal ağlar, bulut altyapıları ve veri merkezleri |
| `172.16.0.0/12`  | `172.16.0.0` – `172.31.255.255`   | Kurumsal ağlar, sanallaştırma ve konteyner ağları          |
| `192.168.0.0/16` | `192.168.0.0` – `192.168.255.255` | Ev, küçük ofis ve yerel ağlar                              |

### Diğer Önemli Özel / Ayrılmış IPv4 Blokları

- **Loopback (`127.0.0.0/8`, yaygın olarak `127.0.0.1`):** Cihazın kendi ağ yığınına (localhost) gönderdiği trafik içindir.

- **Link-Local / APIPA (`169.254.0.0/16`):** DHCP sunucusundan adres alınamadığında yerel bağlantı için kullanılan adrestir.

- **CGNAT Shared Space (`100.64.0.0/10`):** Taşıyıcı düzeyinde NAT (Carrier-Grade NAT) için ayrılmış bloktur.

> Özel ağların internete çıkabilmesi için ağ geçidinde **NAT (Network Address Translation)** kullanılır.

---

## Protokoller

Protokol iki ağ bilgisayarının birbiriyle konuşma dilidir.TCP/IPkatmanlı bir mimari olup her protokol, gerçek pakete bir takım bilgiler ekleyerek sarmalar ve bir sonraki katmanın protokolüne iletir. Bu şekilde sarılıp sarılıp en son fiziksel katmandan (bu genelde bir ethernet veya fiber kart oluyor) karşı tarafa iletilir. Karşı tarafta en dıştan başlanarak paket açılır. Bir katmanda yönlendirme bilgisi varken, diğer katmanda hangi hizmetin (portun) hedeflendiği bilgisi bulunur. Tüm bunların yanında mesajların doğru gelip gelmediğini kontrol eden hata kontrol mekanizmaları ve bu mekanizmalara ait ilave alanlar vardır.

<img src="../images/osi-tcp-ip-modelcover.webp" height="330" />

### TCP Protokolü

**Transmission Control Protocol (TCP)**; bağlantı yönelimli, güvenilir ve sıralı veri iletimi sağlayan aktarım katmanı protokolüdür.

- **Üçlü El Sıkışma (3-Way Handshake):** `SYN` → `SYN-ACK` → `ACK` ile bağlantı kurar

- **Güvenilirlik:** Paket kayıplarını sıra numaraları ve `ACK` onaylarıyla tespit eder, kayıp paketleri yeniden gönderir

- **Akış ve Tıkanıklık Kontrolü:** Alıcıyı ve ağı boğmamak için pencereleme (windowing) ve tıkanıklık kontrol algoritmaları kullanır

- Bağlantı noktaları arasında veri iletişimini sağlaması

- Güvenli veri iletimine olanak tanıması

- Bağlantıda olan iki bilgisayar arasında akış kontrolü sağlaması

- Çoklama (Multiplexing) yöntemi ile birden fazla bağlantıya izin vermesi

- Sadece bağlantı kurulduktan sonra veri iletimi sağlaması

- Gönderilen mesaj parçaları için öncelik ve güvenlik tanımlaması yapılabilmesi

- **Kullanım Alanları:** HTTP/HTTPS, SSH, FTP, SMTP, veritabanı bağlantıları

### UDP Protokolü

**User Datagram Protocol (UDP)**; bağlantısız, düşük gecikmeli ve teslim garantisi vermeyen aktarım katmanı protokolüdür.

- **Hafif Başlık:** El sıkışma, yeniden gönderim ve sıra takibi yükü olmadığı için gecikmesi düşüktür

- UDP protokolü datagram tabanlıdır. Bu nedenle bağlantının açılması, kapatılması gibi operasyonlara gerek yoktur

- UDP toplu yayın (broadcast) – grup yayın (multicast) mesajları için son derece kullanışlıdır

- Datagramların hedeflerine varmaları farklı olarak yönlendirilmeleri sebebi değişik zamanlarda olabilir. Bu nedenle UDP protokolü kullanılarak gönderilen verilerin aynı sıra ile hedeflerine ulaşması mümkün olmayabilir

- UDP protokolü içerisinde sadece isteğe bağlı olarak hata kontrol mekanizması yürütülür

- UDP protokolü, TCP protokolünden daha hızlı ve daha kolaydır. Buna karşın sağlamlık, güvenilirlik gibi kriterler göz önüne alındığı zaman TCP protokolüne nazaran çok fazla dezavantajı vardır

- **Kullanım Alanları:** DNS, DHCP, NTP, VoIP, canlı yayın ve çevrimiçi oyunlar

### ICMP Protokolü

**Internet Control Message Protocol (ICMP)**; ağ katmanında hata bildirimleri ve durum/tanılama mesajları üretmek için kullanılır.

- **Tipik Mesajlar:** `Echo Request` / `Echo Reply` (`ping`), `Destination Unreachable`, `Time Exceeded` (`traceroute` sırasında TTL dolduğunda)

- **Not:** Güvenlik duvarlarında ICMP paketlerinin tamamen engellenmesi, yol MTU keşfi ve ağ arıza tespitini zorlaştırabilir.

---

## Port Numaraları

Aynı hedefte birden fazla servis çalıştırmak için port numarası kullanılır. IP adresi bir bilgisayarı adreslerken, port numarası o bilgisayardaki çalışan servisi adresler. IP adresi bir binanın kapı numarası ise, port numarası kaçıncı kat olduğunu veya daireyi gösterir. Böylece aynı hedefte birden fazla servis varsa bunlar birbirinden ayırt edilir. Örneğin aynı bilgisayarda hem mail gönderim (SMTP) hem de web sunma (HTTP) hizmetleri aynı anda bulunabilir. Mail gönderim için örneğin Thunderbird uygulamasını, sunulan web sayfasını görüntülemek için örneğin Chrome uygulaması kullanılır. Her iki uygulamada aynı sunucuya bağlanacak. Ancak iki uygulamanın konuşma dili (protokol) birbirinden farklıdır. Thunderbird, 25 numaralı porttaki SMTP sunucuya bağlanırken Chrome 80 numaralı porttaki web sunucuya bağlanır. 1024’den küçük port numaraları standarttır ve belli protokollere tahsis edilmiştir. Linux altında standart hizmetlerin listesi `/etc/services` dosyasında bulunur.

Port numaraları **0–65535** aralığındadır ve TCP/UDP üzerinde çalışan uygulamaları ayırt eder:

- **Well-Known Ports (0–1023):** Standart sistem ve ağ servisleri (Linux’ta genellikle ayrıcalıklı/root portlar):
  - `22` — SSH
  - `53` — DNS (TCP/UDP)
  - `80` — HTTP
  - `443` — HTTPS

- **Registered Ports (1024–49151):** Uygulamalar ve servisler için kayıtlı portlar (örneğin `3306` MySQL, `5432` PostgreSQL, `6379` Redis).

- **Dynamic / Ephemeral Ports (49152–65535):** İstemcilerin giden bağlantılarda geçici kaynak port olarak kullandığı aralık.

---

## Ağ Arayüzleri

Linux altında ağ arayüzleri /dev altında sanal bir aygıt olarak yönetilir. Fiziksel erişim türüne göre arayüzler farklı isimlerle çağrılır:

- `lo`: loopback
- `eth`: Ethernet kartları
- `slip`: Seri port modemler
- `ppp`: Noktadan noktaya
- `isdn`: ISDN hat
- `fddi`: Fiber hat

## `ethtool`

Ağ kartı (NIC) sürücü ve donanım seviyesindeki ayarları görüntülemek ve değiştirmek için kullanılır (çoğu dağıtımda `ethtool` paketi ile gelir):

```bash
# Bağlantı durumu, hız ve dupleks bilgisini görüntüleme
ethtool eth0

# Sürücü ve donanım bilgisi
ethtool -i eth0

# Arayüz istatistikleri
ethtool -S eth0

# Hız ve dupleks ayarını manuel belirleme (örnek)
sudo ethtool -s eth0 speed 1000 duplex full autoneg off
```

---

## Ağ Yapılandırması

Linux sistemlerde ağ yapılandırması ve yönlendirme yönetimi `iproute2` paketindeki `ip` komutu ile yapılır.

Bir bilgisayarın yerel ağa (LAN) katılması ve diğer bilgisayarlarla veya internetle veri alışverişi yapabilmesi için bazı temel ağ yapılandırmalarına ihtiyacı vardır.

Bunların başında **IP Address, Netmask, Default Gateway ve DNS** gelir.

**1. IP Address (IP Adresi)**

IP adresi, ağ üzerindeki bilgisayarın kimliğidir. Bilgisayarların birbirlerini tanımasını ve veri paketlerini doğru hedefe göndermesini sağlar.

Örnek:

```
192.168.1.100
```

> Aynı yerel ağdaki bilgisayarların IP adresleri birbirinden farklı olmalıdır.

Örnek:

- Bilgisayar A: `192.168.1.100`
- Bilgisayar B: `192.168.1.101`
- Bilgisayar C: `192.168.1.102`

**2. Netmask (Subnet Mask / Ağ Maskesi)**

Netmask, IP adresinin hangi bölümünün ağ adresini, hangi bölümünün cihaz adresini belirttiğini gösterir.

Örnek:

```
IP Address : 192.168.1.100
Netmask    : 255.255.255.0
CIDR       : /24
```

Bu yapılandırmada:

- Ağ adresi: `192.168.1.0`
- Network yani ağ adresi kısmı: `192.168.1`
- Bu ağdaki hostun yani cihazın adresi: `100`
- Kullanılabilir cihaz adresleri: `192.168.1.1 – 192.168.1.254`
- Broadcast adresi: `192.168.1.255`

Subnet mask değerindeki her 255 sayısına karşılık gelen IP adresindeki oktetlerin **ağ kısmını** temsil ettiğini, ağ adresi dışında kalan kısım ise **host kısmını** temsil eder.

> Netmask sayesinde bilgisayar, hedef IP adresinin kendi yerel ağında olup olmadığını belirler.

**3. Default Gateway (Varsayılan Ağ Geçidi)**

Default Gateway, bilgisayarın kendi yerel ağı dışındaki ağlara ulaşmak için kullandığı yönlendiricidir (Router).

Örnek:

```
Default Gateway : 192.168.1.1
```

Örneğin bilgisayarın `192.168.1.100` IP adresine sahip olduğunu düşünelim.

- `192.168.1.101` adresine veri göndermek isterse doğrudan yerel ağ üzerinden iletişim kurar.
- `8.8.8.8` adresine veri göndermek isterse paketi Default Gateway'e gönderir.

Yani Gateway, diğer ağlara çıkış kapısıdır.

## **4. DNS (Domain Name System)**

DNS, alan adlarını IP adreslerine dönüştüren sistemdir.

Örneğin:

```
www.google.com  →  142.250.x.x
```

Bilgisayarlar ağ iletişiminde IP adreslerini kullanır. DNS sayesinde web sitelerine IP adreslerini ezberlemeden alan adlarıyla erişebiliriz.

Örnek DNS sunucuları:

| DNS sağlayıcısı | Birincil DNS | İkincil DNS     |
| --------------- | ------------ | --------------- |
| Google          | 8.8.8.8      | 8.8.4.4         |
| Cloudflare      | 1.1.1.1      | 1.0.0.1         |
| Quad9           | 9.9.9.9      | 149.112.112.112 |

## **5. Bir bilgisayarın ağ yapılandırması**

<img src="../images/network-topology.png" width="610" />

Bir bilgisayarın örnek ağ ayarları:

| Parametre       | Değer         |
| --------------- | ------------- |
| IP Address      | 192.168.1.100 |
| Netmask         | 255.255.255.0 |
| Network         | 192.168.1.0   |
| Broadcast       | 192.168.1.255 |
| Default Gateway | 192.168.1.1   |
| Primary DNS     | 1.1.1.1       |
| Secondary DNS   | 8.8.8.8       |

## **6. Linux üzerinde yapılandırma**

Örneğin Linux'ta `enp2s0` ağ arayüzünü yapılandıralım.

```
# IP adresi ve netmask
sudo ip addr add 192.168.1.100/24 dev enp2s0

# Default Gateway
sudo ip route add default via 192.168.1.1

# Yapılandırmayı görüntüle
ip addr
ip route
```

DNS ayarı ise ayrıca NetworkManager veya systemd-resolved üzerinden yapılır.

## **7. Bu dört bilginin görevleri**

| Parametre | Görevi                               |
| --------- | ------------------------------------ |
| IP        | Bilgisayarın ağdaki adresi           |
| Netmask   | Yerel ağın sınırlarını belirler      |
| Gateway   | Diğer ağlara ulaşmayı sağlar         |
| DNS       | Alan adlarını IP adreslerine çevirir |

**Önemli ayrım**

Aynı yerel ağdaki iki bilgisayarın birbiriyle iletişim kurması için IP ve uyumlu Netmask yeterlidir. Default Gateway ve DNS, bu yerel iletişim için zorunlu değildir.

İnternete erişim için uygun bir Gateway ve DNS yapılandırması gerekir. Ayrıca yönlendirme ve internet bağlantısının da çalışıyor olması gerekir.

**Öğrenirken aklında şu mantık kalsın:** IP bilgisayarın adresi, Netmask mahallesi, Gateway mahallenin dışına açılan kapısı, DNS ise isimleri adreslere dönüştüren rehberdir.

---

<a id="ip"></a>

## `ip`

🔼 [**Başa Dön**](#basa-don)

`ip` komutu, ağ arayüzleri hakkında bilgi almak ve yapılandırmak için kullanılır.

Sistemimize bağlı bulunan ağ arayüzleri hakkında bilgi almak için `ip a` ya da `ip addr` ya da uzun şekilde `ip address` şeklinde komutumuzu girebiliriz.

```bash
┌──(ahmet㉿kali)-[~]
└─$ ip a

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: eth0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
    link/ether 50:a1:32:3c:bf:2d brd ff:ff:ff:ff:ff:ff
3: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether c4:3d:1a:bc:34:b9 brd ff:ff:ff:ff:ff:ff
    inet 10.43.239.196/24 brd 10.43.239.255 scope global dynamic noprefixroute wlan0
       valid_lft 2000sec preferred_lft 2000sec
    inet6 fe80::1970:5982:3bc5:7e2a/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

> Eğer ağ arayüzleri tarafından gerçekleştirilen paket transferleri hakkında bilgi edinmek istersek `-s` seçeneğini eklenir.

```bash
┌──(ahmet㉿kali)-[~]
└─$ ip -s a

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
    RX:  bytes packets errors dropped  missed   mcast           
         24472     314      0       0       0       0 
    TX:  bytes packets errors dropped carrier collsns           
         24472     314      0       0       0       0 
2: eth0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
    link/ether 50:a1:32:3c:bf:2d brd ff:ff:ff:ff:ff:ff
    RX:  bytes packets errors dropped  missed   mcast           
             0       0      0       0       0       0 
    TX:  bytes packets errors dropped carrier collsns           
             0       0      0       0       0       0 
3: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether c4:3d:1a:bc:34:b9 brd ff:ff:ff:ff:ff:ff
    inet 10.43.239.196/24 brd 10.43.239.255 scope global dynamic noprefixroute wlan0
       valid_lft 1882sec preferred_lft 1882sec
    inet6 fe80::1970:5982:3bc5:7e2a/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
    RX:  bytes packets errors dropped  missed   mcast           
      17296456   23732      0       0       0       0 
    TX:  bytes packets errors dropped carrier collsns           
       9112521   16490      0       0       0       0 
```

- Çıktıdaki “`lo`” ifadesi localhost ya da local loopback olarak bilinen ağ arayüzünü temsil ediyor. Bu arayüz, sayesinde mevcut cihazın kendi kendine ağ trafiği oluşturması ve işlemesi mümkün oluyor. Bu sayede örneğin bir websitesi geliştirirken gerçek ağ trafiği olmadan uygulamanın nasıl çalıştığını test edebiliyoruz.

- İkinci ağ arayüzü olan “`eth0`” ise ethernet bağlantısını (kablo ile bağlantı) temsil eden ağ arayüzüdür.

- Üçüncü ağ arayüzü Wi-Fi (kablosuz bağlantı) aygıtı “`wlan0`” olarak görünüyor.

> 💡 Uyarı: “eth” ve “wlan” ifadeleri arayüz tipini belirtiyorken, bitişik şekilde yazılan sayılar ise kaçıncı ağ arayüzü olduğunu belirtiyor. Örneğin sistemde 3 tane ethernet ağ kartı (network interface card) bağlı olsaydı buradaki çıktılarda “eth0”, “eth1” ve “eth2” şeklinde sırasıyla isimlendirilmiş ethernet arayüzleri görülecekti.

### Ağ Arayüzlerini Açıp Kapatmak | `UP` `DOWN`

Üzerinde işlem yapmak istediğimiz arayüzü `ip link set` komutundan sonra yazıp, yapmak istediğimiz işlem belirtilir.

Ethernet arayüzünü kapatmak için:

```bash
┌──(ahmet㉿kali)-[~]
└─$ sudo ip link set eth0 down
[sudo] password for ahmet:

┌──(ahmet㉿kali)-[~]
└─$ ip address
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST> mtu 1500 qdisc pfifo_fast state DOWN group default qlen 1000
    link/ether 08:00:27:95:bd:54 brd ff:ff:ff:ff:ff:ff
````

> Görüldüğü gibi ethernet bağlantısını temsil eden **eth0** arayüzünün **state** yani durumu **DOWN** olarak gözüküyor.

Kapatmış olduğumuz ağ arayüzünü tekrar aktifleştirmek için `up` seçeneği kullanılır.

```bash
┌──(ahmet㉿kali)-[~]
└─$ sudo ip link set eth0 up

┌──(ahmet㉿kali)-[~]
└─$ ip address             
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 08:00:27:95:bd:54 brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.11/24 brd 192.168.1.255 scope global dynamic noprefixroute eth0
       valid_lft 86398sec preferred_lft 86398sec
    inet6 fe80::a00:27ff:fe95:bd54/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

> `sudo ip link set eth0 up` komutu ile `eth0` arayüzünü tekrar aktifleştirdik.

Network kartı arayüzünün bilgilerini görmek için:

```bash
ethtool -i <network_kartı>
```

➜ Network kartının daha detaylı bilgisini almak için `ethtool -S <network_kartı>` komutu kullanılır.

> Ağda bulunan tüm aygıtları görmek için `netdiscover` komutu kullanılır.

Linux'ta `ip` komutuyla manuel (statik) IP ataması yapabilirsin.

### **1. IP adresi atama**

Örneğin `enp2s0` ağ arayüzüne IP atayalım:

```
sudo ip addr add 192.168.1.100/24 dev enp2s0
```

### **2. Default Gateway atama**

```
sudo ip route add default via 192.168.1.1
```

### **3. DNS sunucusu ayarlama**

`ip` komutu DNS ayarlamaz. DNS için NetworkManager veya `systemd-resolved` kullanılabilir.

### **4. IP adresini değiştirme**

Önce eski IP'yi kaldır:

```
sudo ip addr del 192.168.1.100/24 dev enp2s0
```

Ardından yeni IP ata.

### **5. Yapılandırmayı kontrol et**

```
ip addr
ip route
```

> Not: Bu yöntemle yapılan IP ve route değişiklikleri geçicidir. Bilgisayar yeniden başladığında veya ağ bağlantısı yeniden yapılandırıldığında kaybolabilir.

### **Örnek yapılandırma**

| Parametre | Değer         |
| --------- | ------------- |
| IP        | 192.168.1.100 |
| Netmask   | 255.255.255.0 |
| Gateway   | 192.168.1.1   |
| DNS       | 1.1.1.1       |

IP ataması iki yöntemle yapılır

- `ip` komutuyla geçici olarak
- NetworkManager üzerinden kalıcı olarak

### Yönlendirici Adresi | `route`

Sistemin yönlendirme tablosu hakkında bilgi almak için `ip route` komutunu kullanılır.

```bash
┌──(ahmet㉿kali)-[~]
└─$ ip route
```

Bu çıktılarda, **eth0** ağ arayüzünün **192.168.1.1** adresini **getway** olarak kullandığını belirtiyor. Ayrıca **192.168.1.0/24** adresinin **ağ adresi** olduğunu, **eth0** arayüzünün ise **192.168.1.11 ip adresine sahip** olduğu belirtiliyor.

Yani böylelikle 192.168.1.0/24 ağında 192.168.1.11 ip adresine sahip bir ethernet bağlantısına sahip olduğumu ve harici bir ağ ile iletişime geçmem gerektiğinde default getway olan 192.168.1.1 ip adresine sahip router ile iletişim kurulduğu buradaki çıktılarda gözüküyor.

---

<a id="ping"><a />

## `ping`

🔼 [**Başa Dön**](#basa-don)

`ping` komutu, ağdaki cihazların erişilebilirliğini ve tepki sürelerini kontrol etmek için kullanılan bir araçtır.

```bash
┌──(ahmet㉿kali)-[~]
└─$ ping www.google.com

PING www.google.com (142.251.156.119) 56(84) bytes of data.
64 bytes from 142.251.156.119: icmp_seq=1 ttl=112 time=39.6 ms
64 bytes from 142.251.156.119: icmp_seq=2 ttl=112 time=38.1 ms
64 bytes from 142.251.156.119: icmp_seq=3 ttl=112 time=38.6 ms
64 bytes from 142.251.156.119: icmp_seq=4 ttl=112 time=35.3 ms
64 bytes from 142.251.156.119: icmp_seq=5 ttl=112 time=36.7 ms
64 bytes from 142.251.156.119: icmp_seq=6 ttl=112 time=33.3 ms
64 bytes from 142.251.156.119: icmp_seq=7 ttl=112 time=37.1 ms
64 bytes from 142.251.156.119: icmp_seq=8 ttl=112 time=35.9 ms
^C
--- www.google.com ping statistics ---
8 packets transmitted, 8 received, 0% packet loss, time 7011ms
rtt min/avg/max/mdev = 33.346/36.841/39.646/1.878 ms
```

Verdiğimiz www.google.com domain adresi çözümlenip “142.251.156.119” ip adresi bulunmuş ve bu adrese küçük bir data paketi gönderilmiş. Göndermiş olduğumuz pakete karşılık olarak da www.google.com adresi 64 byte’lık yanıt paketleri göndermiş.

```bash
┌──(ahmet㉿kali)-[~]
└─$ ping -c 3 www.linuxdersleri.net

PING linux-dersleri.github.io (185.199.108.153) 56(84) bytes of data.
64 bytes from cdn-185-199-108-153.github.com (185.199.108.153): icmp_seq=1 ttl=50 time=94.1 ms
64 bytes from cdn-185-199-108-153.github.com (185.199.108.153): icmp_seq=2 ttl=50 time=70.3 ms
64 bytes from cdn-185-199-108-153.github.com (185.199.108.153): icmp_seq=3 ttl=50 time=60.8 ms

--- linux-dersleri.github.io ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 60.795/75.069/94.076/13.992 ms
```

Kaç adet paketin gönderileceğini belirtmek için `-c` seçeneği ile sayı belirtmemiz mümkün.

`ping` komutu varsayılan olarak ipv4 adresleri üzerinde çalışıyor. Eğer ipv6 adresleriyle çalışacaksanız `-6` seçeneği ile bunu özellikle belirtmeniz gerekiyor. 

---

<a id="static-ip"><a />

## Linux’ta IP Sabitleme (Static IP) | `nmcli` / `nmtui`

🔼 [**Başa Dön**](#basa-don)

### 1. IP Sabitleme Nedir?

IP sabitleme, bir ağ arayüzüne **manuel olarak belirlenen IP adresinin** atanmasıdır.
DHCP ile otomatik IP almak yerine sistem her açılışta **aynı IP adresini** kullanır.

------

### 2. Neden IP Sabitlenir?

- Sunucu ve servis erişimleri (SSH, Web, DB) kararlı olur
- Port yönlendirme sorunsuz çalışır
- Firewall ve güvenlik kuralları tutarlı olur
- Ağ yönetimi ve log takibi kolaylaşır

------

## 3. Gerekli Bilgiler

IP sabitlemeden önce aşağıdaki bilgiler bilinmelidir:

- **IP Adresi** → `192.168.1.50`
- **Subnet / Prefix** → `/24` (255.255.255.0)
- **Gateway** → `192.168.1.1`
- **DNS Sunucuları** → `1.1.1.1`, `8.8.8.8`
- **Ağ Arayüzü** → `eth0`, `enp0s3`, `wlan0`

------

### 4. NetworkManager (Masaüstü Sistemler)

#### GUI İle

- DHCP kapatılır
- IPv4 yöntemi **Manual** yapılır
- IP, Gateway ve DNS elle girilir

#### Komut Satırı İle | `nmcli`

```shell
nmcli con show

nmcli con mod "bağlantı_adı" \
  ipv4.method manual \
  ipv4.addresses 192.168.1.50/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "1.1.1.1 8.8.8.8"

nmcli con up "bağlantı_adı"
```

#### `nmcli`

Linux’ta ağ bağlantılarını yönetmek için kullanılan bir komut satırı aracıdır.
NetworkManager paketinin CLI (Command Line Interface) aracıdır.

**Kurulum için:**

Debian/Ubuntu tabanlı:
`sudo apt install network-manager`

Arch tabanlı:
`sudo pacman -S networkmanager`

Fedora:
`sudo dnf install NetworkManager`

**NetworkManager Servisi**

Sistemde kurulu olup olmadığını kontrol etmek için `nmcli --version` komutu kullanılır.

Durum kontrolü:
`systemctl status NetworkManager`

Kapalıysa başlat:
`sudo systemctl start NetworkManager`

Açılışta etkinleştir:
`sudo systemctl enable NetworkManager`

**Ağ cihazlarını listele**

```bash
nmcli device status

# Kısa kullanım:
nmcli dev status
```

**Wi-Fi ağlarını tara**

```bash
nmcli device wifi list

# Kısa kullanım:
nmcli dev wifi
```

**Wi-Fi ağına bağlan**

```bash
nmcli device wifi connect "WifiAdi" password "Şifre"

# Örnek:
nmcli device wifi connect "EvWifi" password "12345678"
```

**Kayıtlı bağlantıları listele**

```bash
nmcli connection show

# Kısa kullanım:
nmcli con show
```

**Bağlantıyı aktif et**

```bash
# Bağlantıyı aç:
nmcli connection up "EvWifi"

# Bağlantıyı kapat:
nmcli connection down "EvWifi"
```

**Wi-Fi kapat / aç**

```bash
# Wi-Fi kapat:
nmcli radio wifi off

# Wi-Fi aç:
nmcli radio wifi on
```

**Ağ kartını kapat / aç**

Örneğin `wlan0` arayüzü için:

```bash
# Kapat:
nmcli device disconnect wlan0

# Aç:
nmcli device connect wlan0
```

**IP Bilgisi Görüntüleme**

```bash
nmcli device show

# Sadece belirli cihaz:
nmcli device show wlan0
```

**Manuel IP Verme**

```bash
nmcli con mod "EvWifi" ipv4.addresses 192.168.1.50/24
nmcli con mod "EvWifi" ipv4.gateway 192.168.1.1
nmcli con mod "EvWifi" ipv4.dns "1.1.1.1 8.8.8.8"
nmcli con mod "EvWifi" ipv4.method manual

# Sonra:
nmcli con up "EvWifi"
```

**DHCP’ye geri dönmek için:**

```bash
nmcli con mod "EvWifi" ipv4.method auto
```

**Hotspot Açma**

```bash
nmcli device wifi hotspot ssid HotspotAdı password 12345678
```

**Canlı Ağ Olaylarını İzleme**

```bash
nmcli monitor

# Kısa kullanım:
nmcli mon
```

**Yardım Alma**

```bash
nmcli help

# Beliri bölüm:
nmcli connection help
```

### `nmtui`

`nmtui` (NetworkManager Text User Interface), Linux sistemlerde ağ bağlantılarını terminal üzerinden yönetmek için kullanılan metin tabanlı bir araçtır.

#### Çalıştırma

```bash
nmtui
```

#### Temel Özellikler

* Wi-Fi ağına bağlanma
* Ethernet ayarlarını düzenleme
* Statik IP tanımlama
* DNS ayarlarını değiştirme
* Ağ bağlantısını aktif/pasif yapma
* Sistem hostname değiştirme

---

#### Menü Seçenekleri

##### Edit a connection

Mevcut ağ bağlantılarını düzenlemek için kullanılır.

Buradan:

* IPv4 / IPv6 ayarları
* Statik IP
* DNS
* Gateway
* Otomatik bağlanma

gibi ayarlar yapılabilir.

---

##### Activate a connection

Ağ bağlantısını etkinleştirmek veya devre dışı bırakmak için kullanılır.

Örneğin:

* Wi-Fi ağına bağlanma
* Ethernet bağlantısını açma/kapatma

---

##### Set system hostname

Bilgisayarın ağ üzerindeki adını değiştirmek için kullanılır.

---

##### Wi-Fi Bağlantısı Örneği

```bash
nmtui
```

Adımlar:

1. `Activate a connection`
2. Wi-Fi ağını seç
3. Şifreyi gir
4. Bağlantıyı etkinleştir

---

##### Statik IP Ayarlama

```bash
nmtui
```

Adımlar:

1. `Edit a connection`
2. Ağ bağlantısını seç
3. `IPv4 CONFIGURATION`
4. `Manual` seç

Örnek bilgiler:

```text
IP Address : 192.168.1.50/24
Gateway    : 192.168.1.1
DNS        : 1.1.1.1, 8.8.8.8
```

---

##### Klavye Kontrolleri

| Tuş        | Görev           |
| ---------- | --------------- |
| Ok Tuşları | Menüde gezinme  |
| Tab        | Alan değiştirme |
| Enter      | Seçim yapma     |
| Space      | İşaretleme      |

---

### Paket Kurulumu

#### Debian / Ubuntu / Kali

```bash
sudo apt install network-manager
```

#### Arch Linux / CachyOS

```bash
sudo pacman -S networkmanager
```

---

#### NetworkManager Servisini Başlatma

```bash
sudo systemctl enable --now NetworkManager
```

Servis durumunu kontrol etmek için:

```bash
systemctl status NetworkManager
```

---

#### nmcli ile farkı

| Araç  | Özellik                       |
| ----- | ----------------------------- |
| nmcli | Komut satırı tabanlı          |
| nmtui | Terminal içinde görsel arayüz |

İkisi de `NetworkManager` altyapısını kullanır.

---

<a id="ssh"><a />

## ssh komutu

🔼 [**Başa Dön**](#basa-don)

SSH, “secure shell” ifadesinin kısaltmasından geliyor. SSH sayesinde uzaktaki sunuculara güvenli şekilde bağlanıp sunucular yönetilebilinir.

SSH kullanabilmek için sunucular üzerinde ssh servisinin aktif olması gerekiyor. Aktif olma durumunu kontrol etmek için `systemctl status ssh.service` komutu kullanılır.

```bash
┌──(ahmet㉿linux)-[~]
└─$ systemctl status ssh.service
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; disabled; vendor preset: disabled)
     Active: active (running) since Tue 2023-08-22 11:56:07 EDT; 1s ago
       Docs: man:sshd(8)
             man:sshd_config(5)
    Process: 23362 ExecStartPre=/usr/sbin/sshd -t (code=exited, status=0/SUCCESS)
   Main PID: 23363 (sshd)
      Tasks: 1 (limit: 12719)
     Memory: 2.2M
        CPU: 29ms
     CGroup: /system.slice/ssh.service
             └─23363 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"
.
.
.
```

SSH ile bu sunucuya bağlanmamız için `ssh kullanıcı-adı@sunucu-ip` komutu girilir.

```bash
$ ssh ali@192.168.1.11

The authenticity of host '192.168.1.11 (192.168.1.11)' can't be established.
ED25519 key fingerprint is SHA256:5bgjOGZMfMpfFhTRv8jTYWq2dCdHA5dVmYb3OCeU6g4.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Taraflar arasında ilk kez bağlantı kurulduğu için, bağlantıyı şifrelemeyi sağlayan anahtar hakkında bilgi sunuluyor. Bu anahtar bağlanılan sistemimde kayıtlı olan bir anahtar olmadığı için bağlantıya güvenme konusunda onay bekleniyor. Emin isek “yes” ile onaylıyoruz. Anahtarı kabul ettikten sonra oturum açabilmem için kullanıcı hesabının parolasını girmemiz gerekiyor. Aradaki tüm bağlantı şifrelendiği için veri trafiğini izleyen hiç kimse trafiği analiz etme noktasında güvenlik riski oluşturamaz.

Sunucuda işiniz bittiğinde `exit` komutu ile mevcut kabuğu kapatmak suretiyle ssh bağlantısını sonlandırabilirsiniz.

### scp

scp , “Secure Copy Protocol” ifadesinin kısaltmasından gelen ve dosyaları güvenli bir şekilde SSH (Secure Shell) üzerinden kopyalamak için kullanılan araçtır.

Kullanım şekli: `scp gönderilecek-dosya kullanıcı-adı@sunucu-ip:hedef-dosya-yolu`

```bash
┌──(ahmet㉿linux)-[~]
└─$ scp ./kali-linux.txt pc@192.168.1.12:/home/pc/Desktop/kaliden-gelen.txt
                                                          
The authenticity of host '192.168.1.12 (192.168.1.12)' can't be established.
ED25519 key fingerprint is SHA256:wkc7gaEfQ4X72cDnzhTSg5TX/OsYaeRJCLvLx26HdyA.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Not: Hedef bilgisayarların lokal ağdaki ip adresini bilmemiz ve her iki bilgisayarlarında ssh servisinin aktif olması gerekir. Dizin kopyalama için `-r` parametresi kullanılır.

Ayrıca mevcut makinden hedef makineye gönderilebileceği gibi, hedefteki makineden mevcut makineye de dosya çekilebilir. Bunun için; hedefteki kullanıcı adı ve ip adresiyle birlikte hangi dosya alınacaksa tam olarak o dosyanın konumu belirtilir. Ve bu dosyanın mevcut makinede hangi dizine kopyalanacağı da tam dizin yolu olarak belirtilir.

```bash
$ scp pc@192.168.1.12:/home/pc/rocky-linux.txt /home/user/rocky-linuxtan-gelen.txt
```

### rsync

Farklı host’lardan veri kopyalamak için kullanılan bir diğer araç rsync’tir (remote synchronization’ın kısaltması). Rsync, scp’ye çok benzer, ancak büyük bir farkı vardır. Rsync, kopyalamaya çalıştığınız yerde zaten veri olup olmadığını önceden kontrol eden özel bir algoritma kullanır ve yalnızca farkları kopyalar. Örneğin, bir dosyayı kopyalıyordunuz ve ağınız kesildi, dolayısıyla kopyalama işlemi yarıda kaldı. Her şeyi baştan kopyalamak yerine rsync sadece kopyalanmamış kısımları kopyalar.

Ayrıca kopyaladığınız bir dosyanın bütünlüğünü checksums ile doğrular. Bu küçük optimizasyonlar daha esnek dosya transferine olanak verir ve rsync’i uzaktan ve yerel dizin senkronizasyonu, veri yedekleme, büyük veri transferleri ve daha fazlası için ideal hale getirir.

Sık kullanılan rsync seçenekleri:

* **v** - verbose output
* **r** - recursive into directories
* **h** - human readable output
* **z** - yavaş bağlantılar için harika olan sıkıştırılmış transfer

Aynı host üzerinde dosyaları kopyala/senkronize et:

```bash
$ rsync -zvr /my/local/directory/one /my/local/directory/two
```

Uzak host’tan yerel host’a dosyaları kopyala/senkronize et:

```bash
$ rsync /local/directory username@remotehost.com:/remote/directory
```

Yerel host’tan uzak host’a dosyaları kopyala/senkronize et:

```bash
$ rsync username@remotehost.com:/remote/directory /local/directory
```

---

<a id="wget"><a />

## wget komutu

🔼 [**Başa Dön**](#basa-don)

`wget`, internet üzerinden dosya indirmek için kullanılan komut satırı aracıdır. HTTP, HTTPS ve FTP protokollerini destekler.

### Kurulum

Debian/Kali/Ubuntu:

```bash
sudo apt install wget
```

### Temel Kullanım

Bir dosya indirme:

```bash
wget https://example.com/dosya.zip
```

Farklı isimle kaydetme:

```bash
wget -O yeni_ad.zip https://example.com/dosya.zip
```

İndirmeye kaldığı yerden devam etme:

```bash
wget -c https://example.com/buyuk_dosya.iso
```

Arka planda indirme:

```bash
wget -b https://example.com/dosya.zip
```

Tüm bir web sitesini indirme:

```bash
wget --mirror https://example.com
```

Toplu şekilde dosya indirmek istediğinizde bu dosyaların linklerini bir dosya içinde toplayıp, bu dosyayı wget aracına -i seçeneği ile “input” yani girdi olarak verebilirsiniz.

```bash
wget -i indirilecekler.txt
```

### Yararlı Seçenekler

| Seçenek | Açıklama |
|----------|----------|
| `-O` | Farklı isimle kaydet |
| `-c` | Kaldığı yerden devam et |
| `-b` | Arka planda çalıştır |
| `-q` | Sessiz mod |
| `--limit-rate=500k` | İndirme hızını sınırla |
| `--mirror` | Site aynalama |

---

## curl komutu

`curl`, URL'ler üzerinden veri alışverişi yapmak için kullanılan güçlü bir komut satırı aracıdır. API testlerinde ve web servisleriyle çalışırken sık kullanılır.

### Kurulum

Debian/Kali/Ubuntu:

```bash
sudo apt install curl
```

### Temel Kullanım

Bir sayfanın içeriğini görüntüleme:

```bash
curl https://example.com
```

Dosya indirme:

```bash
curl -O https://example.com/dosya.zip
```

Farklı isimle kaydetme:

```bash
curl -o yeni_ad.zip https://example.com/dosya.zip
```

HTTP başlıklarını görüntüleme:

```bash
curl -I https://example.com
```

### GET İsteği

```bash
curl https://api.example.com/users
```

### POST İsteği

```bash
curl -X POST https://api.example.com/users \
     -H "Content-Type: application/json" \
     -d '{"isim":"Ahmet"}'
```

### JSON Veri Gönderme

```bash
curl -H "Content-Type: application/json" \
     -d '{"ad":"Ahmet","yas":20}' \
     https://api.example.com
```

### Dosya Yükleme

```bash
curl -F "file=@dosya.txt" https://example.com/upload
```

### Yararlı Seçenekler

| Seçenek | Açıklama |
|----------|----------|
| `-O` | Uzak dosya adıyla kaydet |
| `-o` | Belirtilen isimle kaydet |
| `-I` | HTTP başlıklarını göster |
| `-L` | Yönlendirmeleri takip et |
| `-X` | HTTP metodunu belirt |
| `-H` | HTTP başlığı ekle |
| `-d` | Veri gönder |
| `-F` | Form verisi gönder |
| `-v` | Ayrıntılı çıktı |

---

### wget ve curl Karşılaştırması

| Özellik | wget | curl |
|----------|------|------|
| Dosya indirme | ✓ | ✓ |
| Kaldığı yerden devam | ✓ | Sınırlı |
| Web sitesi aynalama | ✓ | ✗ |
| API testleri | ✗ | ✓ |
| HTTP metodları | Sınırlı | Çok güçlü |
| Script kullanımı | ✓ | ✓ |

## Hangisini Kullanmalı?

- Dosya indirmek için: **wget**
- API testleri için: **curl**
- Web sitesi aynalamak için: **wget**
- HTTP istekleri ve otomasyon için: **curl**

## Yardım Sayfaları

```bash
man wget
man curl
```

Kısa yardım:

```bash
wget --help
curl --help
```

---

<a id="dns"><a />

## DNS Hakkında

🔼 [**Başa Dön**](#basa-don)

Biz özellikle aksini belirtmediğimiz sürece DNS sorguları için router görevini üstelenmiş olan modem cihazının ip adresi kullanılıyor. Bu sayede internet servis sağlayıcısının sunduğu DNS hizmeti vasıtası ile domain adreslerinin ardındaki ip adreslerini öğrenebiliyoruz. Verilen domain adresi `nslookup` komutu ile çözümlenir. nslookup , ilgili domain adresinin hangi ip adresine işaret ettiğinin bilgisini verirken, bu bilginin hangi DNS sunucusu sayesinde alındığını da belirtiyor. Bu sayede mevcut sistemdeki DNS konfigürasyonu tespit edilebilinir.

```bash
┌──(ahmet㉿linux)-[~]
└─$ nslookup www.google.com
Server:         192.168.1.1
Address:        192.168.1.1#53

Non-authoritative answer:
Name:   www.google.com
Address: 142.251.140.4
Name:   www.google.com
Address: 2a00:1450:4017:80f::2004
```

Çıktıda www.google.com adresinin ip adresi çözümlenmiş oldu. Çıktıların başında, bu sorgunun 192.168.1.1 adresindeki DNS hizmeti sayesinde gerçekleştirilmiş olduğunu da görebiliyoruz. Ayrıca buradaki “#53” tanımı da, bu sorgunun gerçekleştirildiği port numarasını belirtiyor. DNS sunucuları varsayılan olarak 53 numaraları porttan sorgulama istekleri aldığı için bu çıktıyı aldık. Yani DNS hizmetinin de aslında bizim “default getway” olarak kullanılan modemimiz tarafından sağlanır.

Eğer siz internet servis sağlayıcınızın veya routerınızın DNS hizmetini kullanmak istemiyorsanız, özel DNS adresleri de belirtebilirsiniz. DNS sorgusu `/etc/resolv.conf` dosyasında belirtilen adrese göre gerçekleştiriliyor.

```bash
┌──(ahmet㉿linux)-[~]
└─$ cat /etc/resolv.conf 
# Generated by NetworkManager
search Home
nameserver 192.168.1.1
```


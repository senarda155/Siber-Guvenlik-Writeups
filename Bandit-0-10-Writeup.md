# OverTheWire Bandit (Seviye 0 - 10) Çözüm Raporu (Writeup)

Bu doküman, Siber Güvenlik Kulübü 1. hafta görevleri kapsamında çözdüğüm **OverTheWire Bandit (0–10)** seviyelerinin adım adım çözümlerini, kullanılan Linux komutlarını ve süreç içinde karşılaşıp aştığım teknik engelleri içermektedir.

---

## Seviye 0 -> 1
* **Amaç:** Ev dizinindeki `readme` dosyasını okuyarak bir sonraki seviyenin şifresini bulmak.
* **Kullanılan Komut:**
```bash
ls
cat readme
```
* **Öğrenilen Kavram:** `ls` mevcut dizindeki dosyaları listeler, `cat` ise düz metin dosyalarının içeriğini terminale yazdırır.

---

## Seviye 1 -> 2
* **Amaç:** Ev dizininde bulunan ve adı `-` (tire) olan dosyayı okumak.
* **Karşılaşılan Sorun ve Çözüm:** Doğrudan `cat -` yazıldığında Linux kabuğu `-` karakterini dosya adı değil "standart girdi" (klavyeden veri bekleme) parametresi olarak yorumladı ve terminal takılı kaldı. Dosyanın klasör olmadığını (`ls -la` çıktısında satırın `d` yerine `-` ile başladığını) doğruladıktan sonra, kabuğa bunun mevcut dizindeki bir dosya olduğunu belirtmek için başına `./` eklendi.
* **Kullanılan Komut:**
```bash
cat ./-
```
* **Öğrenilen Kavram:** Özel karakterlerle başlayan dosya adlarını okurken göreceli yol (`./`) veya girdi yönlendirmesi (`cat < -`) kullanılmalıdır.

---

## Seviye 2 -> 3
* **Amaç:** Adı `--spaces in this filename--` olan, boşluk ve çift tire içeren dosyayı okumak.
* **Karşılaşılan Sorun ve Çözüm:** Dosya adını tırnaksız yazınca kabuk her kelimeyi ayrı bir dosya sandı; başına `./` koymayınca da `--` işaretini geçersiz bir komut seçeneği (flag) olarak algılayıp hata verdi. Dosya adı çift tırnak içine alınıp başına `./` eklenerek (veya `Tab` tuşu ile ters eğik çizgi `\` kaçış karakteri kullanılarak) sorun çözüldü.
* **Kullanılan Komut:**
```bash
cat "./--spaces in this filename--"
```
* **Öğrenilen Kavram:** Boşluk içeren dosya adları tırnak (`"..."`) içine alınmalı veya boşlukların önüne `\` konularak kabuğa tek bir isim olduğu bildirilmelidir.

---

## Seviye 3 -> 4
* **Amaç:** `inhere` klasörü içerisindeki gizli dosyayı bulup okumak.
* **Karşılaşılan Sorun ve Çözüm:** Klasöre girip düz `ls` komutu çalıştırıldığında dizin boş göründü. Linux'ta `.` (nokta) ile başlayan dosyaların gizli olduğu hatırlanarak `-la` parametreleri kullanıldı.
* **Kullanılan Komut:**
```bash
cd inhere
ls -la
cat ./...Hiding-From-You
```
* **Öğrenilen Kavram:** `ls -a` gizli dosyaları gösterir; dosya adı nokta ve tire içerdiği için okurken `./` öneki kullanmak güvenli yöntemdir.

---

## Seviye 4 -> 5
* **Amaç:** `inhere` klasöründeki `-file00` ile `-file09` arasındaki 10 dosyadan yalnızca okunabilir (human-readable) olanı bulmak.
* **Karşılaşılan Sorun ve Çözüm:** Dosyaları tek tek `cat` ile açmaya çalışmak hem bozuk (binary) karakterlerin terminali bozmasına yol açıyor hem de zaman kaybettiriyordu. Tüm dosyaların türünü tek seferde analiz etmek için `file` komutu kullanıldı.
* **Kullanılan Komut:**
```bash
cd inhere
file ./*
cat ./-file07
```
* **Öğrenilen Kavram:** `file ./*` komutu klasördeki tüm dosyaların içerik türünü listeler; çıktıda `ASCII text` olarak görünen dosya okunabilir düz metindir.

---

## Seviye 5 -> 6
* **Amaç:** `inhere` altındaki 20 farklı klasör (`maybehere00` - `maybehere19`) ve yüzlerce dosya arasından; okunabilir metin olan, çalıştırılamayan ve boyutu tam **1033 byte** olan tek dosyayı bulmak.
* **Karşılaşılan Sorun ve Çözüm:** Çok sayıda alt klasörün içine tek tek girmek yerine, dosya özelliklerini filtreleyebilen `find` komutu ile tüm alt dizinler tek seferde tarandı.
* **Kullanılan Komut:**
```bash
cd inhere
find . -type f -size 1033c ! -executable
cat ./maybehere07/.file2
```
* **Öğrenilen Kavram:** `find` komutunda `-type f` sadece dosyaları seçer, `-size 1033c` byte cinsinden tam boyut arar, `! -executable` ise çalıştırma izni olmayanları filtreler.

---

## Seviye 6 -> 7
* **Amaç:** Ev dizininde hiçbir dosya bulunmadığı için tüm sunucuda; sahibi `bandit7`, grubu `bandit6` ve boyutu **33 byte** olan dosyayı bulmak.
* **Karşılaşılan Sorun ve Çözüm:** `ls -la` ile sadece `.bashrc` ve `.profile` gibi sistem dosyalarının olduğu görüldü. Aramayı kök dizinden (`/`) başlatınca yetkisiz dizinlerden dolayı ekrana yüzlerce "Permission denied" hatası aktı. Hata çıktısını (`2`) `/dev/null` içine yönlendirerek ekran temizlendi.
* **Kullanılan Komut:**
```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
```
* **Öğrenilen Kavram:** `2>/dev/null` yönlendirmesi standart hata mesajlarını gizleyerek yalnızca başarılı arama sonuçlarının görünmesini sağlar.

---

## Seviye 7 -> 8
* **Amaç:** On binlerce satırlık `data.txt` dosyası içinde `millionth` kelimesinin yanındaki şifreyi bulmak.
* **Kullanılan Komut:**
```bash
grep "millionth" data.txt
```
* **Öğrenilen Kavram:** Büyük veri dosyalarını ekrana dökmek yerine `grep` ile doğrudan hedef kelimeyi içeren satır filtrelenir.

---

## Seviye 8 -> 9
* **Amaç:** `data.txt` dosyası içinde yalnızca **bir kez** geçen benzersiz satırı bulmak.
* **Karşılaşılan Sorun ve Çözüm:** Tek başına `grep` satır tekrarlarını sayamadığı için `uniq -u` kullanıldı; ancak `uniq` yalnızca alt alta (ardışık) gelen aynı satırları yakalayabildiği için önce `sort` ile dosyanın sıralanması gerekti.
* **Kullanılan Komut:**
```bash
sort data.txt | uniq -u
```
* **Öğrenilen Kavram:** Boru hattı (`|`) ile bir komutun çıktısı diğerine aktarılır. `uniq -u` komutunun doğru çalışması için verinin öncesinde mutlaka `sort` ile sıralanmış olması gerekir.

---

## Seviye 9 -> 10
* **Amaç:** İkili (binary) ve okunamayan verilerle dolu `data.txt` dosyası içinde, önünde birden fazla `=` işareti bulunan okunabilir şifre satırını çıkarmak.
* **Karşılaşılan Sorun ve Çözüm:** Dosya ikili formatta olduğu için düz `grep` komutu dosyayı metin olarak işleyemedi. Önce `strings` komutu ile dosyanın içindeki anlamlı karakter dizileri ayıklandı, ardından `grep` ile `==` içeren satırlar filtrelendi.
* **Kullanılan Komut:**
```bash
strings data.txt | grep "=="
```
* **Öğrenilen Kavram:** `strings` komutu ikili dosyaların içerisindeki okunabilir ASCII metin bloklarını ayıklamak için kullanılır.

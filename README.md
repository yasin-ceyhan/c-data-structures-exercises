# C Data Structures Exercises

C programlama dili kullanılarak geliştirilen temel veri yapıları ve algoritma alıştırmaları.

Bu depo; özellikle tek yönlü bağlı listeler (Singly Linked List), dinamik bellek yönetimi ve işaretçi (Pointer) kullanımı üzerine hazırlanmış uygulama ve ödevleri içerir.

## Proje İçeriği

### Linked List Uygulaması

`linkedList.c` dosyasında menü tabanlı bir konsol uygulaması bulunmaktadır.

Desteklenen işlemler:

- Bağlı listenin başına eleman ekleme
- Bağlı listenin sonuna eleman ekleme
- Belirli bir konuma eleman ekleme
- Belirli bir konumdaki elemanı silme
- Değerine göre ilk eşleşen elemanı silme
- Bağlı listeyi görüntüleme

### Bağlı Liste Ödevleri

| Dosya | Açıklama |
|---|---|
| `odev1.c` | Listede eleman arama |
| `odev2.c` | İlk eşleşen elemanı silme |
| `odev3.c` | Tüm eşleşen elemanları silme |
| `odev4.c` | Eleman tekrar sayısını bulma |
| `odev5.c` | Elemanın ilk bulunduğu indeksi bulma |
| `odev6.c` | Listedeki tüm elemanlara sabit bir sayı ekleme |

## Kullanılan Teknolojiler

- **Programlama Dili:** C
- **Standart Kütüphaneler:** `stdio.h`, `stdlib.h`, `stdbool.h`, `locale.h`
- **Bellek Yönetimi:** `malloc()` ve `free()`
- **Veri Yapıları:** Singly Linked List

## Proje Yapısı

```text
c-data-structures-exercises/
│
├── linkedList.c
├── odev1.c
├── odev2.c
├── odev3.c
├── odev4.c
├── odev5.c
├── odev6.c
├── odev7.c
├── queue.c
├── stack.c
├── struct.c
└── README.md
```

## Derleme ve Çalıştırma

Projeyi derlemek için GCC gibi bir C derleyicisi kullanılabilir.

Örnek olarak bağlı liste uygulamasını derlemek:

```bash
gcc linkedList.c -o linkedList
```

Linux ortamında çalıştırmak:

```bash
./linkedList
```

Windows ortamında çalıştırmak:

```bash
linkedList.exe
```

Ödev dosyaları da ayrı ayrı derlenebilir. Örneğin:

```bash
gcc odev1.c -o odev1
```

## Amaç

Bu çalışmaların amacı, temel veri yapılarının çalışma mantığını öğrenmek; işaretçiler, dinamik bellek yönetimi ve bağlı liste işlemleri üzerinde uygulama yaparak algoritmik problem çözme becerisini geliştirmektir.

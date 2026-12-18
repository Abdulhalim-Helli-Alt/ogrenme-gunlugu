# C++ std::list (Çift Yönlü Bağlı Liste) Kullanımı

## Nerede karşılaştım?
Bilgisayar mühendisliği veri yapıları çalışmalarında ve C++ Standart Şablon Kütüphanesi (STL) konteynerlerini incelerken dinamik bellek yönetimi ve araya hızlı eleman ekleme/silme işlemleri sırasında bu yapıyla karşılaştım.

## Ne öğrendim?
`std::list`, bellekte ardışık olmayan düğümlerden oluşan çift yönlü bağlı liste (doubly-linked list) yapısıdır. `std::vector` yapısının aksine indeks ile doğrudan erişim (`[]`) sunmaz; ancak listenin başına, sonuna veya iterator ile işaret edilen herhangi bir ara konuma $O(1)$ sabit zaman karmaşıklığıyla eleman ekleme ve silme imkânı sağlar.

## Örnek
```cpp
#include <iostream>
#include <list>

using namespace std;

int main() {
    list<int> sayilar = {20, 30};

    sayilar.push_front(10); // Listenin başına ekler: 10, 20, 30
    sayilar.push_back(40);  // Listenin sonuna ekler: 10, 20, 30, 40

    auto it = sayilar.begin();
    ++it; // ikinci elemana (20) ilerler
    sayilar.insert(it, 15); // 20'den önce 15 ekler: 10, 15, 20, 30, 40

    for (int s : sayilar) {
        cout << s << " ";
    }
    return 0;
}
```

## Kaynak
[cppreference - std::list](https://en.cppreference.com/w/cpp/container/list)

# C++ if-else Koşul Yapıları

## Nerede karşılaştım?
Programlama dersinde kullanıcıdan alınan veriye veya bir not değerine göre farklı sonuçlar yazdırmamız gereken bir uygulama yaparken if-else koşul yapılarıyla karşılaştım.

## Ne öğrendim?
if-else yapısı, belirtilen koşulun doğru (true) ya da yanlış (false) olmasına göre programın akışını yönlendirir. İlk koşul sağlanmazsa else if ile başka koşullar kontrol edilir, hiçbir koşul sağlanmazsa else bloğu çalışır.

## Örnek
```cpp
#include <iostream>
using namespace std;

int main() {
    int notDegeri = 75;

    if (notDegeri >= 50) {
        cout << "Dersten gectiniz." << endl;
    } else {
        cout << "Dersten kaldiniz." << endl;
    }

    return 0;
}
```

## Kaynak
[C++ Conditions and If Statements - W3Schools](https://www.w3schools.com/cpp/cpp_conditions.asp)

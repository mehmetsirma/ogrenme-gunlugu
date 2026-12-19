# C++ if-else Koşul Yapıları

Programlama dersinde öğrendiğim if-else yapısı, bir koşulun doğru (true) ya da yanlış (false) olmasına göre farklı kod bloklarını çalıştırmak için kullanılır.

## Temel Kullanım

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

## Kısa Özet
* if: Belirtilen koşul doğruysa çalışır.
* else if: İlk koşul yanlışsa yeni bir koşul kontrol etmek için kullanılır.
* else: Hiçbir koşul sağlanmadığında çalışır.

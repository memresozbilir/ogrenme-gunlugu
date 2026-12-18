
# C++ Diziler (Arrays)

## Nerede karşılaştım?
C++ programlama dersinde birden fazla veriyi tek bir değişken adı altında saklamayı öğrenirken diziler konusuyla karşılaştım.

## Ne öğrendim?
Diziler, aynı veri tipindeki birden fazla değeri tek bir isim altında saklamamızı sağlar. Dizilerde elemanlara indeks numarası ile ulaşılır. İlk elemanın indeksi 0'dır.

## Örnek
```cpp
#include <iostream>
using namespace std;

int main() {
    int sayilar[5] = {10, 20, 30, 40, 50};

    cout << sayilar[0] << endl;
    cout << sayilar[2] << endl;

    return 0;
}
```

## Kaynak
[W3Schools - C++ Arrays](https://www.w3schools.com/cpp/cpp_arrays.asp)

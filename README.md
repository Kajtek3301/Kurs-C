# Kurs-C



zad 4
#include<iostream>

using namespace std;

int main()
{
    int cena_benzyny, cena_przejazdu;
    cout << "podaj cene benzyny: ";
    cin >> cena_benzyny;
    cout << "koszt przejazdu:" << (cena_benzyny * 9 * 3.35);

    return 0;
}

zad 3
#include<iostream>

using namespace std;

int main()
{
    int temp;

    cout << "podaj temperature w celcjuszach:";
    cin >> temp;
    cout << "temperatura w fahrenheitach: " << ((temp * 9 / 5) + 32) ";
        return 0;
}

zad 2
#include<iostream>

using namespace std;

int main()
{
    int promień;

    cout << "podaj promień: ";
    cin >> promień;
    cout << "pole: " << (promień * promień * 3.14159265359);
    cout << " obwód: " << (2 * promień * 3.14159265359);
    return 0;
}
zad 1
#include<iostream>

using namespace std;

int main()
{
    int pierwsza_liczba, druga_liczba, trzecia_liczba;

    cout << "podaj pierwszą liczbe: ";
    cin >> pierwsza_liczba;
    cout << "podaj drugą liczbe: ";
    cin >> druga_liczba;
    cout << "podaj trzecią liczbe: ";
    cin >> trzecia_liczba;
    cout << "średnia: " << (pierwsza_liczba + druga_liczba + trzecia_liczba) / 3;
    return 0;
}

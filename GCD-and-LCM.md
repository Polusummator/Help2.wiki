# НОД и НОК

НОД (GCD) - наибольший общий делитель

```cpp
int a, b;
cin >> a >> b;
while (a != 0) {
    b %= a;
    swap(a, b);
}
cout << b << endl;
```

НОК (LCM) - наименьшее общее кратное

$LCM(a, b) = \frac{(a \cdot b)}{GCD(a, b)}$
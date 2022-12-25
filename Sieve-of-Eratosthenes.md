# Решето Эратосфена

Решето Эратосфена ищет все простые числа до заданного

```py
N = int(input())  # До какого числа мы ищем простые числа
isPrime = [True] * (N + 1)  # Создание списка из True
Primes = []  # Список, в котором будут простые числа
for d in range(2, N + 1):
    if isPrime[d]:
        Primes.append(d)
        for i in range(d ** 2, N + 1, 2):  # Убираем лишние числа
            isPrime[i] = False
print(Primes)
```

Алгоритм выше работает за $O(n \log{\log{n}})$

Существует алгоритм решета, работающий за $O(n)$:

```cpp
vector<int> lp(N + 1, 0), pr;  // lp[i] - минимальный простой делитель числа i; pr - список простых чисел

for (int i = 2; i <= N; i++) {
    if (!lp[i]) {  // простое число или нет
        lp[i] = i;
        pr.push_back(i);
    }
    for (int j = 0; j < pr.size() && pr[j] * i <= N && pr[j] <= lp[i]; j++)
        lp[pr[j] * i] = pr[j];
}
```

С помощью второго алгоритма можно выполнить факторизацию числа

```cpp
vector<int> factorize(int n, const vector<int>& lp) {
    vector<int> ans;
    while (n > 1) {
        ans.push_back(lp[n]);
        n /= lp[n];
    }
    return ans;
}
```

# Топологическая сортировка

**Топологическая сортировка** применяется на ориентированных графах \
Результат сортировки - массив вершин, в котором выполняется условие "рёбра идут только вправо" (рёбра идут от вершин в начале к вершинам в конце) \
Сортировка невозможна в графе с циклами

Сортировка пишется с использованием DFS \
Код:
```cpp
int n;
vector<bool> used;
vector<int> ts;

void dfs_ts(int v) {
    used[v] = true;
    for (int u : g[v]) {
        if (!used[u])
            dfs_ts(u);
    }
    ts.push_back(v);
}

void top_sort() {
    used.assign(n, false);
    for (int v = 0; v < n; v++)
        if (!used[v])
            dfs_ts(v);
    reverse(ts.begin(), ts.end());
}
```

Также для топологической сортировки существует **алгоритм Кана**\
Его идея заключается в том, что на каждом шаге мы точно можем добавить в сортировку вершину с входящей степенью `0` \
А после добавления этой вершины удаляем все рёбра, идущие из этой вершины

```cpp
int n;
vector<vector<int>> graph;
vector<int> ts;
vector<int> used;
vector<int> in;

void topsort() {
    queue<int> q;
    for (int i = 0; i < n; ++i) {
        if (!in[i]) {
            q.push(i);
        }
    }
    while (!q.empty()) {
        int v = q.front();
        q.pop();
        ts.push_back(v + 1);
        for (int u : graph[v]) {
            in[u]--;
            if (!in[u]) {
                q.push(u);
            }
        }
    }
}

signed main() {
    int m;
    cin >> n >> m;
    graph.resize(n);
    used.resize(n);
    in.resize(n);
    for (int i = 0; i < m; ++i) {
        int v, u;
        cin >> v >> u;
        v--;
        u--;
        graph[v].push_back(u);
        ++in[u];
    }
    topsort();
    if (ts.size() != n) {
        cout << "-1\n"; // если в ответе есть не все вершины, то в графе есть цикл
    }
    else {
        cout << ts << el;
    }
    return 0;
}
```

Этот алгоритм позволяет найти минимальную лексикографическую топологическую сортировку \
Достаточно лишь заменить `queue` на какую-нибудь очередь с приоритетом (кучу, `set`,...) и каждый раз доставать из структуры вершину с наименьшим номером
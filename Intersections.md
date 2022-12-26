# Пересечения

Проверка, пересекаются ли два отрезка
```cpp
int dP(const Point& a, const Point& b) { // скалярное
    return a.x * b.x + a.y * b.y;
}
int cP(const Point& a, const Point& b) { // векторное
    return a.x * b.y - a.y * b.x;
}
bool inter(int a, int b, int c, int d) {
    if (a > b) {
        swap(a, b);
    }
    if (c > d) {
        swap(c, d);
    }
    return max(a, c) <= min(b, d);
}
istream& operator>>(istream& in, Point& p) {
    in >> p.x >> p.y;
    return in;
}
signed main() {
    Point a, b, c, d;
    cin >> a >> b >> c >> d;
    if (cP(b - a, c - a) * cP(b - a, d - a) <= 0 && cP(d - c, a - c) * cP(d - c, b - c) <= 0 && inter(a.x, b.x, c.x, d.x) && inter(a.y, b.y, c.y, d.y)) {
        Yes;
    }
    else {
        No;
    }
    return 0;
}
```
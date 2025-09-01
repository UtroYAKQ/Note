# st表

使用条件：满足f(a, a) = a,即可使用st表，如gcd， max，min

```c++
struct ST {
    int st[N][25];
    void init(int n) {
        for (int j = 1; (1 << j) <= n; j ++) {
            for (int i = 1; i + (1 << j) - 1 <= n; i ++) {
                st[i][j] = max(st[i][j - 1], st[i + (1 << j - 1)][j - 1]);
            }
        }
    }

    int query(int l, int r) {
        int x = log2(r - l + 1); 
        return max(st[l][x], st[r - (1 << x) + 1][x]); 
    }
};

```


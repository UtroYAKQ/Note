# 换根dp
## 点权

```c++
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
const int N = 1e5 + 5;
const ll INFF = 0x3f3f3f3f3f3f3f3f;

void solve() {
    int n;
    std::cin >> n;
    std::vector<int> c(n + 1), w(n + 1);
    std::vector<std::vector<int>> adj(n + 1);
    std::vector<ll> d1(n + 1, 0), d2(n + 1, 0), up(n + 1, 0);
    std::vector<int> st(n + 1);
    for (int i = 1; i <= n; i ++) {
        std::cin >> c[i];
    }
    
    for (int i = 1; i <= n; i ++) {
        std::cin >> w[i];
    }
    
    for (int i = 1; i < n; i ++) {
        int u, v;
        std::cin >> u >> v;
        adj[u].emplace_back(v);
        adj[v].emplace_back(u);
    }
    
    auto dfs_down = [&](auto self, int u, int fa) -> void {
        d1[u] = d2[u] = w[u];
        
        for (auto v: adj[u]) {
            if (v == fa) continue;
            self(self, v, u);
            ll d = d1[v] + w[u];
            if (d > d1[u]) {
                d2[u] = d1[u], d1[u] = d, st[u] = v;
            }
            else if (d > d2[u]) {
                d2[u] = d;
            }
        }
    };
    
    auto dfs_up = [&](auto self, int u, int fa) -> void {
        
        for (auto v: adj[u]) {
            if (v == fa) continue;
            if (st[u] == v) up[v] = std::max({up[u] + w[u], d2[u], 0ll});
            else up[v] = std::max({up[u] + w[u], d1[u], 0ll});
            self(self, v, u);
        }
    };
    
    dfs_down(dfs_down, 1, -1);
    dfs_up(dfs_up, 1, -1);
    
    std::vector<ll> ans(n + 1, -INFF);
    
    for (int i = 1; i <= n; i ++) {
        ans[c[i]] = std::max(ans[c[i]], std::max(d1[i] + up[i], d1[i] + d2[i] - w[i]));
//         std::cout << c[i];
    }
    
    for (int i = 1;  i <= n; i ++) {
        if (ans[i] == -INFF) std::cout << -1 << " ";
        else std::cout << ans[i] << " ";
    }
    std::cout << std::endl;
}


int main() {
    int T = 1;
    
    std::cin >> T;
    while (T --) solve();
    return 0;
}
```

## 线权

```c++
auto dfs_down = [&](auto self, int u, int fa) -> void {
    for (auto &[v, w]: adj[u]) {
        if (v == fa) continue;
        self(self, v, u);
        ll d = d1[v] + w;
        if (d > d1[u]) {
            d2[u] = d1[u], d1[u] = d, st[u] = v;
        }
        else if (d > d2[u]) {
             d2[u] = d;
        }
    }
};
    
auto dfs_up = [&](auto self, int u, int fa) -> void {
    for (auto &[v, w]: adj[u]) {
        if (v == fa) continue;
        if (st[u] == v) up[v] = std::max(up[u], d2[u]) + w;
        else up[v] = std::max(up[u], d1[u]) + w;
        self(self, v, u);
    }
};
    
dfs_down(dfs_down, 1, -1);
dfs_up(dfs_up, 1, -1);


```


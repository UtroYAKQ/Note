# 雾之湖的冰精

雾之湖里有一只聪慧的冰精，她会进行9以内的加法运算，然而当计算的结果超过9了她的脑子就会陷入红温。  

小红拿到了一棵树，每个节点的权值为$a_i$。她想选择一条简单路径，使得该路径权值和不超过9，请你帮小红计算有多少种选择方案。  

我们认为，一个合法的路径应至少包含2个节点。u->v或者v->u我们视为同一条路径。

---

第一行输入一个正整数$n$，代表树的节点数量。 

第二行输入$n$个正整数$a_i$，代表每个节点的权值。

接下来$n-1$行，每行输入两个正整数$u$和$v$，代表树的一条边。 

$1\leq n \leq 10^5$  

$0\leq a_i \leq 9$  

$1\leq u,v \leq n$

---

## code

```c++
#include <bits/stdc++.h>
using ll = long long;

void solve() {
    int n;
    std::cin >> n;
    
    std::vector<int> a(n + 1);
    std::vector<std::vector<int>> G(n + 1);
    
    for (int i = 1; i <= n; i ++) {
        std::cin >> a[i];
    }
    
    for (int i = 1, u, v; i < n; i ++) {
        std::cin >> u >> v;
        
        G[u].push_back(v);
        G[v].push_back(u);
    }
    //定义 dp[u][i]为结点u为路径的一个端点，且路径总和不超过j的方案总数
    ll ans = 0;
    std::vector<std::vector<ll>> dp(n + 1, std::vector<ll>(10));
    
    auto dfs = [&](auto &&self, int u, int fa) -> void {
        std::vector<ll> s(10);
        for (auto v: G[u]) {
            if (v == fa) continue;
            self(self, v, u);
            for (int i = a[u]; i <= 9; i ++) {
                dp[u][i] = dp[u][i] + dp[v][i - a[u]];
            }
            
            for (int i = 0; i <= 9; i ++) {
                for (int j = 0; j <= 9 - i - a[u]; j ++) {
                    ans += dp[v][i] * s[j];
                }
            }
            
            for (int i = 0; i <= 9; i ++) {
                s[i] += dp[v][i];
            }
        }
        
        for (int i = 0; i <= 9; i ++) ans += dp[u][i];
        
        dp[u][a[u]] ++;
    };
    
    dfs(dfs, 1, 0);
    
    std::cout << ans << std::endl;
}

int main() {
    std::ios::sync_with_stdio(0);
    std::cin.tie(0), std::cout.tie(0);

    int T = 1;
    // cin >> T;
    
    while (T--) solve();
    
    return 0;
}
```


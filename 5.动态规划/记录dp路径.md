# 记录dp路径
## 小红的二分图构造
$ \hspace{15pt} $小红希望你构造一个二分图，满足第 $i$ 个节点的度数恰好等于 $d_i$ 。你能帮帮她吗？  

$\hspace{15pt}$二分图是一张满足如下条件的图：它的节点可以被分成两个不相交的集合 $U$ 与 $V$ ，使得图中的每一条边都连接 $U$ 中的一个节点与 $V$ 中的一个节点。

---

$\hspace{15pt}$第一行输入一个正整数 $n \left(1\leq n \leq 100\right)$ ，代表二分图的节点数量。  
$\hspace{15pt}$第二行输入 $n$ 个正整数 $d_1, d_2, \cdots, d_n \left(1\leq d_i \leq n-1\right)$ ，代表每个节点的度数。

---

$\hspace{15pt}$如果答案不存在，直接输出 $-1$ 。  

$\hspace{15pt}$否则，请参考下方的格式输出。  
$\hspace{15pt}$第一行输出一个整数 $m$ 代表边的数量。  
$\hspace{15pt}$接下来的 $m$ 行，每行输出两个正整数 $u,v \left(1\leq u,v \leq n\right)$ 代表节点 $u$ 和节点 $v$ 有一条边连接。  
$\hspace{15pt}$构造的图可以包含重边，但不能包含自环。构造的最终的图可以不连通，你只需要保证每个连通分量均为二分图。  

$\hspace{15pt}$如果存在多个解决方案，您可以输出任意一个，系统会自动判定是否正确。注意，自测运行功能可能因此返回错误结果，请自行检查答案正确性。

---

### 输入

```
3
1 2 1
```

### 输出
```
2
1 2
2 3
```

### 说明
> 构造的图是一棵树，显然所有树都是二分图。  

### code

```c++
#include<bits/stdc++.h>
using ll = long long;
#define debug(x) std::cout << "[debug]" << " = " << x << '\n'
typedef std::pair<int,int> pii;
const int N = 1e7 + 5, MOD = 1e9 + 7;
const int INF = 0x3f3f3f3f;
const ll INFF = 0x3f3f3f3f3f3f3f3f;
int dx[] = {0, -1, 0, 1}, dy[] = {-1, 0, 1, 0};

void solve() {
    int n;
    std::cin >> n;
    std::vector<int> a(n + 1);

    ll sum = 0;
    for (int i = 1; i <= n; i ++) {
        std::cin >> a[i];
        sum += a[i];
    }

    if (sum & 1) {
        std::cout << "-1\n";
        return;
    }

    std::vector<std::vector<int>> dp(n + 1, std::vector<int> (sum / 2 + 1, 0));
    std::vector<std::vector<pii>> way(n + 1, std::vector<pii> (sum / 2 + 1));
    dp[0][0] = 1;

    for (int i = 1; i <= n; i ++) {
        for (int j = 0; j <= sum / 2; j ++) {
            dp[i][j] = dp[i - 1][j];
            way[i][j] = {i - 1, j};

            if (j >= a[i] and dp[i - 1][j - a[i]]) {
                dp[i][j] |= dp[i - 1][j - a[i]];
                way[i][j] = {i - 1, j - a[i]};
            }
        }
    }

    if (!dp[n][sum / 2]) {
        std::cout << "-1\n";
        return;
    }


    std::vector<int> ans;
    int x = n, y = sum / 2;

    while (y) {
        if (way[x][y].second != y) ans.push_back(x);
        std::tie(x, y) = way[x][y];

        std::cout << x << " " << y << std::endl;
    }
    
    std::vector<int> opposite;
    for (int i = 1; i <= n; i ++) {
        if (find(ans.begin(), ans.end(), i) == ans.end()) {
            opposite.push_back(i);
        }
    }
    std::vector<int> line1, line2;

    for (auto item: opposite) {
        for (int i = 1; i <= a[item]; i ++) {
            line1.push_back(item);
        }
    }

    for (auto item: ans) {
        for (int i = 1; i <= a[item]; i ++) {
            line2.push_back(item);
        }
    }

    for (int i = 0; i < line1.size(); i ++) {
        std::cout << line1[i] << " " << line2[i] << std::endl;
    }
    
}

int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(0); std::cout.tie(0);
    //std::cout << std::fixed << std::setprecision(2);

    int T = 1;
    // std::cin >> T;
    while(T --) solve();

    return 0;
}

```


# 数位dp

> 求[a, b]中有多少个不降数 eg:112、123、235

```c++
#include <bits/stdc++.h>

const int N = 13;
int f[N][N]; //一共有i位，且最高位为j、

int dp(int n) {
    if (n == 0) return 1;

    std::vector<int> a;
    
    int res = 0;
    int last = 0;//前缀信息
    
    while (n) a.push_back(n % 10), n /= 10; //分解数位
    
    for (int i = a.size() - 1; i >= 0; i --) {
        int x = a[i];
        
        //1 ~ x - 1
        for (int j = last; j < x; j ++) {
            res += f[i + 1][j];
        }
        
        //x
        if (x < last) break;
        if (!i) res ++;
        
        last = x;
    }
    
    return res;
}

int main() {
    for (int i = 1; i < N; i ++) {
        for (int j = 0; j <= 9; j ++) {
            if (i == 1) {
                f[i][j] = 1;
                continue;
            }
            for (int k = j; k <= 9; k ++) {
                f[i][j] += f[i - 1][k];
            }
        }
    }
    
    
    int l, r;
    while(std::cin >> l >> r) {
         std::cout << dp(r) - dp(l - 1) << std::endl;
    }
    return 0;
}
```


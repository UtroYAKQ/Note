# KMP

## 前缀函数

$s = ATAATA$

$\pi_i = 第i个前缀的最长匹配真前后缀的长度$

|  下标  |  0   |  1   |  2   |  3   |  4   |   5    |
| :----: | :--: | :--: | :--: | :--: | :--: | :----: |
| 字符串 |  A   |  T   |  A   |  A   |  T   |   A    |
|  前缀  |  A   |  AT  | ATA  | ATAA | ATAA | ATAATA |
| $\pi$  |  0   |  0   |  1   |  1   |  2   |   3    |

### 前缀函数求法

```c++
std::vector<int> pi(str.size());
for (int i = 1; i < str.size(); i ++) {
    int len = pi[i - 1];
    while (len != 0 && str[i] != str[len]) {
        len = pi[len - 1];
    }
    
    if (str[i] == str[len]) {
        pi[i] = len + 1;
    }
}
```



## KMP

$模式串p = ATAATA$

$主串s = AGCATAATAATTAA$

> 将模式串与主串拼接，即$\lambda = p + "\#" + s$，寻找是否存在$\pi_i = len(p)$ 
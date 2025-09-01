# 字典树

```c++
struct trie {
  int nex[N][26], cnt;
  int exist[N];  // 该结点结尾的字符串个数

  void insert(std::string s) {  // 插入字符串
    int p = 0;
    for (int i = 0; i < s.size(); i++) {
      int c = s[i] - 'a';
      if (!nex[p][c]) nex[p][c] = ++ cnt;  // 如果没有，就添加结点
      p = nex[p][c];
    }
    exist[p] ++;
  }

  bool find(std::string s) {  // 查找字符串
    int p = 0;
    for (int i = 0; i < l; i++) {
      int c = s[i] - 'a';
      if (!nex[p][c]) return 0;
      p = nex[p][c];
    }
    return exist[p];
  }
};
```




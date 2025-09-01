# SG函数

```C++
int mex (set<int> a) {//求集合的mex
    int minn = 0;
    while (a.count(minn)) minn++;
    return minn;
}

void output() {
    vector<int> SG(N, -1);
    function<int(int)> sg = [&](int x) -> int {
        if (x == 0) return SG[0] = 0;
        if (SG[x] != -1) return SG[x];
        set<int> st;
        for (int i = 0; i < x; i ++) {
            st.insert(sg(i));
        }
        for (int i = 1; i < x; i ++) {
            for (int j = 1; j < x; j ++) {
                for (int k = 1; k < x; k ++) {
                    if (i + j + k == x) {
                        st.insert(sg(i) ^ sg(j) ^ sg(k));
                    }
                }
            }
        }
        return SG[x] = mex(st);
    };
    for (int i = 1; i <= 50; i++) {
        cout << sg(i) << ' ';
        if (i % 10 == 0) cout << endl;
    }
    cout << '\n';
}

int main(){
    output();
    return 0;
}
```


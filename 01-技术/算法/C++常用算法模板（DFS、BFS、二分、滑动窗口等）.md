# C++常用算法模板（DFS、BFS、二分、滑动窗口等）

这是一份偏刷题/OJ 风格的 C++ 模板速查表，目标是：

- 看到题型，能快速想到对应写法
- 打开就能复制，稍微改变量名就能用
- 尽量统一成竞赛和面试里最常见的格式

默认使用 `C++17`。

---

## 0. 通用头部

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using pii = pair<int, int>;

const int INF = 0x3f3f3f3f;
const ll LINF = 0x3f3f3f3f3f3f3f3fLL;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    return 0;
}
```

---

## 1. DFS

### 1.1 图 DFS

适合：连通块、判环、遍历整张图、树的递归处理。

```cpp
int n;
vector<vector<int>> g;
vector<int> vis;

void dfs(int u) {
    vis[u] = 1;
    for (int v : g[u]) {
        if (vis[v]) continue;
        dfs(v);
    }
}

int main() {
    cin >> n;
    g.assign(n + 1, {});
    vis.assign(n + 1, 0);

    int m;
    cin >> m;
    while (m--) {
        int u, v;
        cin >> u >> v;
        g[u].push_back(v);
        g[v].push_back(u);
    }

    int cc = 0;
    for (int i = 1; i <= n; ++i) {
        if (!vis[i]) {
            ++cc;
            dfs(i);
        }
    }
}
```

### 1.2 网格 DFS

适合：岛屿数量、连通块染色、迷宫搜索。

```cpp
int n, m;
vector<string> grid;
vector<vector<int>> vis;
int dx[4] = {-1, 1, 0, 0};
int dy[4] = {0, 0, -1, 1};

bool inArea(int x, int y) {
    return x >= 0 && x < n && y >= 0 && y < m;
}

void dfs(int x, int y) {
    vis[x][y] = 1;
    for (int k = 0; k < 4; ++k) {
        int nx = x + dx[k];
        int ny = y + dy[k];
        if (!inArea(nx, ny)) continue;
        if (vis[nx][ny]) continue;
        if (grid[nx][ny] == '0') continue;
        dfs(nx, ny);
    }
}
```

### 1.3 回溯 / 枚举型 DFS

适合：全排列、子集、组合、切割、N 皇后。

```cpp
vector<int> path;
vector<vector<int>> ans;
vector<int> used;
vector<int> nums;

void dfs() {
    if ((int)path.size() == (int)nums.size()) {
        ans.push_back(path);
        return;
    }

    for (int i = 0; i < (int)nums.size(); ++i) {
        if (used[i]) continue;
        used[i] = 1;
        path.push_back(nums[i]);
        dfs();
        path.pop_back();
        used[i] = 0;
    }
}
```

如果是组合/子集，通常写成“从 `start` 开始选”：

```cpp
vector<int> path;
vector<vector<int>> ans;
vector<int> nums;

void dfs(int start) {
    ans.push_back(path);
    for (int i = start; i < (int)nums.size(); ++i) {
        path.push_back(nums[i]);
        dfs(i + 1);
        path.pop_back();
    }
}
```

---

## 2. BFS

### 2.1 普通 BFS

适合：最短步数、无权图最短路、层序遍历。

```cpp
int n;
vector<vector<int>> g;
vector<int> dist;

void bfs(int s) {
    queue<int> q;
    dist.assign(n + 1, -1);
    dist[s] = 0;
    q.push(s);

    while (!q.empty()) {
        int u = q.front();
        q.pop();

        for (int v : g[u]) {
            if (dist[v] != -1) continue;
            dist[v] = dist[u] + 1;
            q.push(v);
        }
    }
}
```

### 2.2 网格 BFS

```cpp
int n, m;
vector<string> grid;
vector<vector<int>> dist;
int dx[4] = {-1, 1, 0, 0};
int dy[4] = {0, 0, -1, 1};

bool inArea(int x, int y) {
    return x >= 0 && x < n && y >= 0 && y < m;
}

int bfs(int sx, int sy) {
    queue<pair<int, int>> q;
    dist.assign(n, vector<int>(m, -1));
    dist[sx][sy] = 0;
    q.push({sx, sy});

    while (!q.empty()) {
        auto [x, y] = q.front();
        q.pop();

        for (int k = 0; k < 4; ++k) {
            int nx = x + dx[k];
            int ny = y + dy[k];
            if (!inArea(nx, ny)) continue;
            if (grid[nx][ny] == '#') continue;
            if (dist[nx][ny] != -1) continue;
            dist[nx][ny] = dist[x][y] + 1;
            q.push({nx, ny});
        }
    }

    return dist[n - 1][m - 1];
}
```

### 2.3 多源 BFS

适合：多个起点同时扩散，例如最近 0、腐烂橘子、地图扩张。

```cpp
queue<pair<int, int>> q;
vector<vector<int>> dist(n, vector<int>(m, -1));

for (int i = 0; i < n; ++i) {
    for (int j = 0; j < m; ++j) {
        if (grid[i][j] == '1') {
            q.push({i, j});
            dist[i][j] = 0;
        }
    }
}

while (!q.empty()) {
    auto [x, y] = q.front();
    q.pop();
    for (int k = 0; k < 4; ++k) {
        int nx = x + dx[k];
        int ny = y + dy[k];
        if (!inArea(nx, ny)) continue;
        if (dist[nx][ny] != -1) continue;
        dist[nx][ny] = dist[x][y] + 1;
        q.push({nx, ny});
    }
}
```

---

## 3. 二分

### 3.1 普通二分查找

适合：有序数组里找某个值、找第一个大于等于、最后一个小于等于。

```cpp
int binarySearch(vector<int>& a, int target) {
    int l = 0, r = (int)a.size() - 1;
    while (l <= r) {
        int mid = l + (r - l) / 2;
        if (a[mid] == target) return mid;
        if (a[mid] < target) l = mid + 1;
        else r = mid - 1;
    }
    return -1;
}
```

找第一个 `>= target`：

```cpp
int lowerBound(vector<int>& a, int target) {
    int l = 0, r = (int)a.size();
    while (l < r) {
        int mid = l + (r - l) / 2;
        if (a[mid] >= target) r = mid;
        else l = mid + 1;
    }
    return l;
}
```

### 3.2 二分答案

适合：最小化最大值、最大化最小值，只要答案具有单调性就能二分。

```cpp
bool check(int mid) {
    // 判断答案 mid 是否可行
    return true;
}

int solve() {
    int l = 0, r = 1000000000;
    while (l < r) {
        int mid = l + (r - l) / 2;
        if (check(mid)) r = mid;
        else l = mid + 1;
    }
    return l;
}
```

如果要找“最大的可行值”，常写成：

```cpp
int solve() {
    int l = 0, r = 1000000000;
    while (l < r) {
        int mid = l + (r - l + 1) / 2;
        if (check(mid)) l = mid;
        else r = mid - 1;
    }
    return l;
}
```

---

## 4. 双指针

### 4.1 相向双指针

适合：反转、回文判断、两数之和（有序数组）。

```cpp
bool isPalindrome(string s) {
    int l = 0, r = (int)s.size() - 1;
    while (l < r) {
        if (s[l] != s[r]) return false;
        ++l;
        --r;
    }
    return true;
}
```

### 4.2 快慢指针

适合：去重、删除元素、链表找环、链表中点。

```cpp
int removeElement(vector<int>& nums, int val) {
    int slow = 0;
    for (int fast = 0; fast < (int)nums.size(); ++fast) {
        if (nums[fast] != val) {
            nums[slow++] = nums[fast];
        }
    }
    return slow;
}
```

---

## 5. 滑动窗口

### 5.1 最长型窗口

适合：最长无重复子串、最多包含 K 种字符、最长合法连续段。

```cpp
int longestSubstring(string s) {
    vector<int> cnt(256, 0);
    int left = 0;
    int ans = 0;

    for (int right = 0; right < (int)s.size(); ++right) {
        cnt[s[right]]++;

        while (cnt[s[right]] > 1) {
            cnt[s[left]]--;
            left++;
        }

        ans = max(ans, right - left + 1);
    }
    return ans;
}
```

### 5.2 最短型窗口

适合：最小覆盖子串、最短满足和大于等于 `target` 的子数组。

```cpp
int minSubArrayLen(int target, vector<int>& nums) {
    int left = 0;
    int sum = 0;
    int ans = INF;

    for (int right = 0; right < (int)nums.size(); ++right) {
        sum += nums[right];

        while (sum >= target) {
            ans = min(ans, right - left + 1);
            sum -= nums[left];
            left++;
        }
    }

    return ans == INF ? 0 : ans;
}
```

---

## 6. 前缀和与差分

### 6.1 一维前缀和

适合：快速求区间和。

```cpp
int n;
vector<int> a(n + 1), pre(n + 1, 0);

for (int i = 1; i <= n; ++i) {
    pre[i] = pre[i - 1] + a[i];
}

int rangeSum(int l, int r) {
    return pre[r] - pre[l - 1];
}
```

### 6.2 二维前缀和

适合：子矩阵求和。

```cpp
int n, m;
vector<vector<int>> a(n + 1, vector<int>(m + 1));
vector<vector<int>> pre(n + 1, vector<int>(m + 1, 0));

for (int i = 1; i <= n; ++i) {
    for (int j = 1; j <= m; ++j) {
        pre[i][j] = pre[i - 1][j] + pre[i][j - 1] - pre[i - 1][j - 1] + a[i][j];
    }
}

int query(int x1, int y1, int x2, int y2) {
    return pre[x2][y2] - pre[x1 - 1][y2] - pre[x2][y1 - 1] + pre[x1 - 1][y1 - 1];
}
```

### 6.3 一维差分

适合：区间加法，最后统一还原。

```cpp
int n;
vector<int> diff(n + 2, 0);

void add(int l, int r, int val) {
    diff[l] += val;
    diff[r + 1] -= val;
}

vector<int> build() {
    vector<int> a(n + 1, 0);
    for (int i = 1; i <= n; ++i) {
        a[i] = a[i - 1] + diff[i];
    }
    return a;
}
```

---

## 7. 单调栈

适合：下一个更大元素、每日温度、柱状图最大矩形。

```cpp
vector<int> nextGreater(vector<int>& nums) {
    int n = nums.size();
    vector<int> ans(n, -1);
    stack<int> st;

    for (int i = 0; i < n; ++i) {
        while (!st.empty() && nums[i] > nums[st.top()]) {
            ans[st.top()] = nums[i];
            st.pop();
        }
        st.push(i);
    }
    return ans;
}
```

如果要找左右边界，常见写法：

```cpp
vector<int> leftLess(n), rightLess(n);
stack<int> st;

for (int i = 0; i < n; ++i) {
    while (!st.empty() && a[st.top()] >= a[i]) st.pop();
    leftLess[i] = st.empty() ? -1 : st.top();
    st.push(i);
}

while (!st.empty()) st.pop();

for (int i = n - 1; i >= 0; --i) {
    while (!st.empty() && a[st.top()] >= a[i]) st.pop();
    rightLess[i] = st.empty() ? n : st.top();
    st.push(i);
}
```

---

## 8. 单调队列

适合：滑动窗口最大值、最小值。

```cpp
vector<int> maxSlidingWindow(vector<int>& nums, int k) {
    deque<int> q;
    vector<int> ans;

    for (int i = 0; i < (int)nums.size(); ++i) {
        while (!q.empty() && q.front() <= i - k) q.pop_front();
        while (!q.empty() && nums[q.back()] <= nums[i]) q.pop_back();
        q.push_back(i);
        if (i >= k - 1) ans.push_back(nums[q.front()]);
    }
    return ans;
}
```

---

## 9. 堆 / 优先队列

适合：Top K、合并有序流、每次取最值。

大根堆：

```cpp
priority_queue<int> maxHeap;
```

小根堆：

```cpp
priority_queue<int, vector<int>, greater<int>> minHeap;
```

存二元组：

```cpp
priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
```

---

## 10. 并查集

适合：连通性、朋友圈、岛屿合并、Kruskal。

```cpp
struct DSU {
    vector<int> fa, sz;

    DSU(int n) {
        fa.resize(n + 1);
        sz.assign(n + 1, 1);
        iota(fa.begin(), fa.end(), 0);
    }

    int find(int x) {
        if (fa[x] == x) return x;
        return fa[x] = find(fa[x]);
    }

    bool unite(int x, int y) {
        x = find(x);
        y = find(y);
        if (x == y) return false;
        if (sz[x] < sz[y]) swap(x, y);
        fa[y] = x;
        sz[x] += sz[y];
        return true;
    }

    bool same(int x, int y) {
        return find(x) == find(y);
    }
};
```

---

## 11. 拓扑排序

适合：课程表、依赖关系、DAG 排序。

```cpp
int n, m;
vector<vector<int>> g(n + 1);
vector<int> indeg(n + 1, 0);

for (int i = 0; i < m; ++i) {
    int u, v;
    cin >> u >> v;
    g[u].push_back(v);
    indeg[v]++;
}

queue<int> q;
for (int i = 1; i <= n; ++i) {
    if (indeg[i] == 0) q.push(i);
}

vector<int> topo;
while (!q.empty()) {
    int u = q.front();
    q.pop();
    topo.push_back(u);

    for (int v : g[u]) {
        if (--indeg[v] == 0) q.push(v);
    }
}

bool hasCycle = ((int)topo.size() != n);
```

---

## 12. 最短路

### 12.1 Dijkstra

适合：边权非负的单源最短路。

```cpp
using pii = pair<int, int>;
int n, m;
vector<vector<pii>> g;
vector<int> dist;

void dijkstra(int s) {
    dist.assign(n + 1, INF);
    priority_queue<pii, vector<pii>, greater<pii>> pq;

    dist[s] = 0;
    pq.push({0, s});

    while (!pq.empty()) {
        auto [d, u] = pq.top();
        pq.pop();
        if (d != dist[u]) continue;

        for (auto [v, w] : g[u]) {
            if (dist[v] > dist[u] + w) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }
}
```

### 12.2 Floyd

适合：多源最短路，`n` 比较小。

```cpp
int n;
vector<vector<int>> dis(n + 1, vector<int>(n + 1, INF));

for (int i = 1; i <= n; ++i) dis[i][i] = 0;

for (int k = 1; k <= n; ++k) {
    for (int i = 1; i <= n; ++i) {
        for (int j = 1; j <= n; ++j) {
            dis[i][j] = min(dis[i][j], dis[i][k] + dis[k][j]);
        }
    }
}
```

---

## 13. 最小生成树

### 13.1 Kruskal

适合：无向图最小生成树。

```cpp
struct Edge {
    int u, v, w;
    bool operator<(const Edge& other) const {
        return w < other.w;
    }
};

int kruskal(int n, vector<Edge>& edges) {
    sort(edges.begin(), edges.end());
    DSU dsu(n);
    int mst = 0, cnt = 0;

    for (auto& e : edges) {
        if (!dsu.unite(e.u, e.v)) continue;
        mst += e.w;
        cnt++;
        if (cnt == n - 1) break;
    }

    if (cnt != n - 1) return -1;
    return mst;
}
```

---

## 14. 树状数组

适合：单点修改、前缀和查询；或者区间和转化。

```cpp
struct BIT {
    int n;
    vector<int> tree;

    BIT(int n) : n(n), tree(n + 1, 0) {}

    int lowbit(int x) {
        return x & -x;
    }

    void add(int x, int val) {
        for (int i = x; i <= n; i += lowbit(i)) {
            tree[i] += val;
        }
    }

    int sum(int x) {
        int res = 0;
        for (int i = x; i > 0; i -= lowbit(i)) {
            res += tree[i];
        }
        return res;
    }

    int rangeSum(int l, int r) {
        return sum(r) - sum(l - 1);
    }
};
```

---

## 15. 线段树

适合：区间查询、区间修改、维护区间最值/和。

```cpp
struct SegTree {
    struct Node {
        int l, r;
        long long sum, lazy;
    };

    vector<Node> tr;
    vector<int> a;

    SegTree(int n, vector<int>& arr) {
        tr.resize(n * 4 + 4);
        a = arr;
        build(1, 1, n);
    }

    void pushUp(int u) {
        tr[u].sum = tr[u << 1].sum + tr[u << 1 | 1].sum;
    }

    void apply(int u, long long val) {
        tr[u].sum += (tr[u].r - tr[u].l + 1) * val;
        tr[u].lazy += val;
    }

    void pushDown(int u) {
        if (tr[u].lazy == 0) return;
        apply(u << 1, tr[u].lazy);
        apply(u << 1 | 1, tr[u].lazy);
        tr[u].lazy = 0;
    }

    void build(int u, int l, int r) {
        tr[u] = {l, r, 0, 0};
        if (l == r) {
            tr[u].sum = a[l];
            return;
        }
        int mid = (l + r) >> 1;
        build(u << 1, l, mid);
        build(u << 1 | 1, mid + 1, r);
        pushUp(u);
    }

    void update(int u, int l, int r, int val) {
        if (l <= tr[u].l && tr[u].r <= r) {
            apply(u, val);
            return;
        }
        pushDown(u);
        int mid = (tr[u].l + tr[u].r) >> 1;
        if (l <= mid) update(u << 1, l, r, val);
        if (r > mid) update(u << 1 | 1, l, r, val);
        pushUp(u);
    }

    long long query(int u, int l, int r) {
        if (l <= tr[u].l && tr[u].r <= r) return tr[u].sum;
        pushDown(u);
        int mid = (tr[u].l + tr[u].r) >> 1;
        long long res = 0;
        if (l <= mid) res += query(u << 1, l, r);
        if (r > mid) res += query(u << 1 | 1, l, r);
        return res;
    }
};
```

---

## 16. Trie 字典树

适合：前缀匹配、单词查找、字符串集合。

```cpp
struct Trie {
    struct Node {
        int nxt[26];
        bool end;
        Node() {
            memset(nxt, 0, sizeof(nxt));
            end = false;
        }
    };

    vector<Node> tr;

    Trie() {
        tr.push_back(Node());
    }

    void insert(const string& s) {
        int p = 0;
        for (char ch : s) {
            int c = ch - 'a';
            if (!tr[p].nxt[c]) {
                tr[p].nxt[c] = tr.size();
                tr.push_back(Node());
            }
            p = tr[p].nxt[c];
        }
        tr[p].end = true;
    }

    bool search(const string& s) {
        int p = 0;
        for (char ch : s) {
            int c = ch - 'a';
            if (!tr[p].nxt[c]) return false;
            p = tr[p].nxt[c];
        }
        return tr[p].end;
    }

    bool startsWith(const string& s) {
        int p = 0;
        for (char ch : s) {
            int c = ch - 'a';
            if (!tr[p].nxt[c]) return false;
            p = tr[p].nxt[c];
        }
        return true;
    }
};
```

---

## 17. KMP

适合：字符串匹配，在线性时间里找模式串。

```cpp
vector<int> getNext(const string& p) {
    int m = p.size();
    vector<int> ne(m, 0);
    for (int i = 1, j = 0; i < m; ++i) {
        while (j > 0 && p[i] != p[j]) j = ne[j - 1];
        if (p[i] == p[j]) j++;
        ne[i] = j;
    }
    return ne;
}

int kmp(const string& s, const string& p) {
    vector<int> ne = getNext(p);
    for (int i = 0, j = 0; i < (int)s.size(); ++i) {
        while (j > 0 && s[i] != p[j]) j = ne[j - 1];
        if (s[i] == p[j]) j++;
        if (j == (int)p.size()) {
            return i - j + 1;
        }
    }
    return -1;
}
```

---

## 18. 动态规划

### 18.1 线性 DP

适合：爬楼梯、打家劫舍。

```cpp
int rob(vector<int>& nums) {
    int n = nums.size();
    if (n == 0) return 0;
    if (n == 1) return nums[0];

    vector<int> dp(n, 0);
    dp[0] = nums[0];
    dp[1] = max(nums[0], nums[1]);

    for (int i = 2; i < n; ++i) {
        dp[i] = max(dp[i - 1], dp[i - 2] + nums[i]);
    }
    return dp[n - 1];
}
```

### 18.2 0-1 背包

适合：每个物品只能用一次。

```cpp
int n, bag;
vector<int> w(n + 1), v(n + 1);
vector<int> dp(bag + 1, 0);

for (int i = 1; i <= n; ++i) {
    for (int j = bag; j >= w[i]; --j) {
        dp[j] = max(dp[j], dp[j - w[i]] + v[i]);
    }
}
```

### 18.3 完全背包

适合：物品可以重复使用。

```cpp
for (int i = 1; i <= n; ++i) {
    for (int j = w[i]; j <= bag; ++j) {
        dp[j] = max(dp[j], dp[j - w[i]] + v[i]);
    }
}
```

### 18.4 LIS 最长递增子序列

朴素 DP：

```cpp
int lengthOfLIS(vector<int>& nums) {
    int n = nums.size();
    vector<int> dp(n, 1);
    int ans = 1;
    for (int i = 0; i < n; ++i) {
        for (int j = 0; j < i; ++j) {
            if (nums[i] > nums[j]) {
                dp[i] = max(dp[i], dp[j] + 1);
            }
        }
        ans = max(ans, dp[i]);
    }
    return ans;
}
```

二分优化：

```cpp
int lengthOfLIS(vector<int>& nums) {
    vector<int> tail;
    for (int x : nums) {
        auto it = lower_bound(tail.begin(), tail.end(), x);
        if (it == tail.end()) tail.push_back(x);
        else *it = x;
    }
    return tail.size();
}
```

### 18.5 区间 DP

适合：回文、戳气球、合并区间。

```cpp
int n;
vector<vector<int>> dp(n, vector<int>(n, 0));

for (int len = 2; len <= n; ++len) {
    for (int l = 0; l + len - 1 < n; ++l) {
        int r = l + len - 1;
        dp[l][r] = INF;
        for (int k = l; k < r; ++k) {
            dp[l][r] = min(dp[l][r], dp[l][k] + dp[k + 1][r]);
        }
    }
}
```

---

## 19. 记忆化搜索

适合：状态不规则，但存在重复子问题。

```cpp
vector<int> memo;

int dfs(int x) {
    if (x <= 1) return x;
    if (memo[x] != -1) return memo[x];
    return memo[x] = dfs(x - 1) + dfs(x - 2);
}
```

---

## 20. 分治法

适合：一个大问题能拆成若干个同类型小问题，分别递归求解后再合并答案。典型题有归并排序、逆序对、最大子段和、最近点对。

### 20.1 通用分治模板

分治的核心一般就三步：`划分`、`递归`、`合并`。

```cpp
vector<int> a;

int solve(int l, int r) {
    if (l == r) {
        return a[l];  // 递归边界
    }

    int mid = l + (r - l) / 2;
    int leftAns = solve(l, mid);
    int rightAns = solve(mid + 1, r);

    // 如果需要统计横跨左右两边的答案，在这里补 merge 逻辑
    return max(leftAns, rightAns);  // 按题意修改
}
```

如果题目只是“拆开递归，不需要显式合并”，常见写法像快速排序；如果题目要求统计“跨中点”的贡献，重点通常就在 `merge` 过程。

### 20.2 分治求最大子段和

适合：经典分治题，维护区间总和、最大前缀和、最大后缀和、区间最大子段和。

```cpp
struct Node {
    long long sum, lmax, rmax, tmax;
};

vector<int> a;

Node merge(const Node& L, const Node& R) {
    Node res;
    res.sum = L.sum + R.sum;
    res.lmax = max(L.lmax, L.sum + R.lmax);
    res.rmax = max(R.rmax, R.sum + L.rmax);
    res.tmax = max({L.tmax, R.tmax, L.rmax + R.lmax});
    return res;
}

Node solve(int l, int r) {
    if (l == r) {
        long long x = a[l];
        return {x, x, x, x};
    }

    int mid = l + (r - l) / 2;
    Node left = solve(l, mid);
    Node right = solve(mid + 1, r);
    return merge(left, right);
}

long long maxSubArray(vector<int>& nums) {
    if (nums.empty()) return 0;
    a = nums;
    return solve(0, (int)a.size() - 1).tmax;
}
```

---

## 21. 排序与选择

这一部分是前面偏题型模板之外，经常单独手写的经典基础算法。

### 21.1 快速排序

适合：原地排序，平均时间复杂度 `O(n log n)`。

```cpp
void quickSort(vector<int>& a, int l, int r) {
    if (l >= r) return;

    int i = l, j = r;
    int pivot = a[l + (r - l) / 2];

    while (i <= j) {
        while (a[i] < pivot) i++;
        while (a[j] > pivot) j--;
        if (i <= j) {
            swap(a[i], a[j]);
            i++;
            j--;
        }
    }

    if (l < j) quickSort(a, l, j);
    if (i < r) quickSort(a, i, r);
}
```

### 21.2 归并排序

适合：稳定排序，也常用于“边排序边统计信息”。

```cpp
void mergeSort(vector<int>& a, int l, int r) {
    if (l >= r) return;

    int mid = l + (r - l) / 2;
    mergeSort(a, l, mid);
    mergeSort(a, mid + 1, r);

    vector<int> tmp;
    int i = l, j = mid + 1;

    while (i <= mid && j <= r) {
        if (a[i] <= a[j]) tmp.push_back(a[i++]);
        else tmp.push_back(a[j++]);
    }
    while (i <= mid) tmp.push_back(a[i++]);
    while (j <= r) tmp.push_back(a[j++]);

    for (int k = 0; k < (int)tmp.size(); ++k) {
        a[l + k] = tmp[k];
    }
}
```

### 21.3 归并排序求逆序对

适合：统计数组中有多少对 `i < j` 且 `a[i] > a[j]`。

```cpp
long long mergeCount(vector<int>& a, int l, int r) {
    if (l >= r) return 0;

    int mid = l + (r - l) / 2;
    long long ans = mergeCount(a, l, mid) + mergeCount(a, mid + 1, r);

    vector<int> tmp;
    int i = l, j = mid + 1;

    while (i <= mid && j <= r) {
        if (a[i] <= a[j]) {
            tmp.push_back(a[i++]);
        } else {
            ans += mid - i + 1;
            tmp.push_back(a[j++]);
        }
    }

    while (i <= mid) tmp.push_back(a[i++]);
    while (j <= r) tmp.push_back(a[j++]);

    for (int k = 0; k < (int)tmp.size(); ++k) {
        a[l + k] = tmp[k];
    }

    return ans;
}
```

### 21.4 快速选择

适合：找第 `k` 小元素，平均时间复杂度 `O(n)`。

这里约定 `k` 是下标，也就是 `0` 表示最小值。

```cpp
int quickSelect(vector<int>& a, int l, int r, int k) {
    if (l == r) return a[l];

    int i = l, j = r;
    int pivot = a[l + (r - l) / 2];

    while (i <= j) {
        while (a[i] < pivot) i++;
        while (a[j] > pivot) j--;
        if (i <= j) {
            swap(a[i], a[j]);
            i++;
            j--;
        }
    }

    if (k <= j) return quickSelect(a, l, j, k);
    if (k >= i) return quickSelect(a, i, r, k);
    return a[k];
}
```

### 21.5 堆排序

适合：手写堆排序，结果为升序。

```cpp
void heapify(vector<int>& a, int n, int i) {
    int largest = i;
    int left = i * 2 + 1;
    int right = i * 2 + 2;

    if (left < n && a[left] > a[largest]) largest = left;
    if (right < n && a[right] > a[largest]) largest = right;

    if (largest != i) {
        swap(a[i], a[largest]);
        heapify(a, n, largest);
    }
}

void heapSort(vector<int>& a) {
    int n = a.size();

    for (int i = n / 2 - 1; i >= 0; --i) {
        heapify(a, n, i);
    }

    for (int i = n - 1; i > 0; --i) {
        swap(a[0], a[i]);
        heapify(a, i, 0);
    }
}
```

### 21.6 C++ STL 排序工具

刷题里很多时候直接用 STL 更快。

```cpp
sort(a.begin(), a.end());
stable_sort(a.begin(), a.end());
reverse(a.begin(), a.end());

// 第 k 小放到 a[k]，左边都不大于它，右边都不小于它
nth_element(a.begin(), a.begin() + k, a.end());
```

---

## 22. 数学与位运算常用模板

### 22.1 最大公约数 / 最小公倍数

```cpp
long long gcdll(long long a, long long b) {
    return b == 0 ? a : gcdll(b, a % b);
}

long long lcmll(long long a, long long b) {
    return a / gcdll(a, b) * b;
}
```

### 22.2 快速幂

适合：`a^b` 很大时快速计算，也常用于模意义下幂运算。

```cpp
long long qpow(long long a, long long b, long long mod) {
    long long res = 1 % mod;
    a %= mod;
    while (b > 0) {
        if (b & 1) res = res * a % mod;
        a = a * a % mod;
        b >>= 1;
    }
    return res;
}
```

### 22.3 埃氏筛

适合：求 `1` 到 `n` 的所有质数。

```cpp
vector<int> sieve(int n) {
    vector<int> primes;
    vector<bool> isPrime(n + 1, true);
    if (n >= 0) isPrime[0] = false;
    if (n >= 1) isPrime[1] = false;

    for (int i = 2; i <= n; ++i) {
        if (isPrime[i]) {
            primes.push_back(i);
            if ((long long)i * i <= n) {
                for (int j = i * i; j <= n; j += i) {
                    isPrime[j] = false;
                }
            }
        }
    }
    return primes;
}
```

### 22.4 线性筛

适合：更高效地筛质数，复杂度近似 `O(n)`。

```cpp
vector<int> linearSieve(int n) {
    vector<int> primes;
    vector<int> isComposite(n + 1, 0);

    for (int i = 2; i <= n; ++i) {
        if (!isComposite[i]) primes.push_back(i);
        for (int p : primes) {
            if ((long long)i * p > n) break;
            isComposite[i * p] = 1;
            if (i % p == 0) break;
        }
    }
    return primes;
}
```

### 22.5 枚举子集

适合：状态压缩 DP、枚举某个集合的所有子集。

```cpp
int mask = 13;
for (int sub = mask; sub; sub = (sub - 1) & mask) {
    // sub 是 mask 的一个非空子集
}

// 如果想把空集也算上：
for (int sub = mask; ; sub = (sub - 1) & mask) {
    // 处理 sub
    if (sub == 0) break;
}
```

### 22.6 常见位运算技巧

```cpp
int lowbit(int x) {
    return x & -x;
}

bool isPowerOfTwo(int x) {
    return x > 0 && (x & (x - 1)) == 0;
}

int bitCount(unsigned int x) {
    return __builtin_popcount(x);
}

int highestBit(unsigned int x) {
    if (x == 0) return -1;
    return 31 - __builtin_clz(x);
}
```

---

## 23. 常见写题提醒

- 图题先想清楚：是无权最短路用 `BFS`，还是带权最短路用 `Dijkstra`
- 看到“有序”或“答案满足单调性”，先想 `二分`
- 看到“连续子数组/子串”，先想 `滑动窗口` 或 `前缀和`
- 看到“区间加、最后统一求值”，先想 `差分`
- 看到“下一个更大/更小”，先想 `单调栈`
- 看到“动态维护窗口最值”，先想 `单调队列`
- 看到“连通性合并”，先想 `并查集`
- 看到“依赖顺序”，先想 `拓扑排序`
- 看到“字符串匹配”，先想 `KMP`
- 看到“每个物品选或不选”，先想 `背包 DP`
- 看到“第 k 大 / 第 k 小”，先想 `快速选择` 或 `堆`
- 看到“逆序对统计”，先想 `归并排序`
- 看到“幂次取模”，先想 `快速幂`
- 看到“质数、约数、筛法预处理”，先想 `埃氏筛 / 线性筛`

---

## 24. 一份最常用的刷题骨架

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
const int INF = 0x3f3f3f3f;

void solve() {
    // 读入
    // 建图 / 建数组
    // 套对应模板
    // 输出答案
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int T = 1;
    // cin >> T;
    while (T--) solve();
    return 0;
}
```

如果你后面想继续扩成“图论模板大全”或者“LeetCode 高频模板大全”，可以直接在这份文档后面继续追加。

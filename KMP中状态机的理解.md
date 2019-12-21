首先引入KMP算法的问题，这里参考了[leetcode 28](https://leetcode-cn.com/problems/implement-strstr/)的题目：

#### 实现 strStr() 函数。

#### 给定一个 haystack 字符串和一个 needle 字符串，在 haystack 字符串中找出 needle 字符串出现的第一个位置 (从0开始)。如果不存在，则返回  -1。

KMP算法的关键就是根据needle字符串创建出一个状态机，创建好状态机后直接根据haystack字符串沿着状态机运行即可。这里的状态机和之前在数字电路中学过的状态机原理上是一样的：只要根据电路得出了状态机剩下的只要沿着状态机持续运行下去即可，一个经典的例子就是计数器。

参考数电中学过的状态机，KMP算法中的状态机也就很好理解了：当前状态表示匹配到第几位字符，下一状态表示遇到某一字符后跳转的状态，条件就是匹配中遇到的字符。将字符用ASCII 码表示后，我们便可以用一个二维数组new int[][]表示状态机。其中行表示当前状态，列表示遇到的字符也就是状态机的条件，数组中存储的值即为该条件下下一步跳转的状态。

### 状态机数组的构造：

状态机是根据needle字符串构造的，构造的关键在于找到下一位字符不匹配时回跳的状态。例如needle为ABABC，若下一步遇到的字符一直是像A->B->A->B->C这样出现的，状态机中他们就是依次连接的一条直线。但若遇到不匹配，例如ABABA这种情况，就需要我们在状态机中找到回退代价最小的点。

下面是ABABC的状态机：

![](https://pic.leetcode-cn.com/2c6f7637f9847df2a8250f8290a660d0f57c9139fca7fd8c3b874b101d4a0d61-file_1568963023128)

这里我们主要探讨的是回退状态的构造，先看一下代码：

```java
public class KMP {
    private int[][] dp;
    private String pat;

    public KMP(String pat) {
        this.pat = pat;
        int M = pat.length();
        // dp[状态][字符] = 下个状态
        dp = new int[M][256];
        // base case
        dp[0][pat.charAt(0)] = 1;
        // 影子状态 X 初始为 0
        int X = 0;
        // 构建状态转移图（稍改的更紧凑了）
        for (int j = 1; j < M; j++) {
            for (int c = 0; c < 256; c++) {
                dp[j][c] = dp[X][c];
            dp[j][pat.charAt(j)] = j + 1;
            // 更新影子状态
            X = dp[X][pat.charAt(j)];
        }
    }

    public int search(String txt) {
        int M = pat.length();
        int N = txt.length();
        // pat 的初始态为 0
        int j = 0;
        for (int i = 0; i < N; i++) {
            // 计算 pat 的下一个状态
            j = dp[j][txt.charAt(i)];
            // 到达终止态，返回结果
            if (j == M) return i - M + 1;
        }
        // 没到达终止态，匹配失败
        return -1;
    }
}
```

代码中x表示回退后到达的状态，回退的策略是：将之后的所有操作交给回退后的状态，也就是将匹配退回到这一x状态。
而为了实现回退代价最小，那么构造后的状态 X 总是落后状态 j 一个状态，但与 j 具有最长的相同前缀。

构造回退状态的代码是X = dp[X][pat.charAt(j)];


构造的过程其实就是模拟字符匹配的过程，我们发现，这句代码和匹配的代码如出一辙：

```java
int j = 0;
for (int i = 0; i < N; i++) {
    // 当前是状态 j，遇到字符 txt[i]，
    // pat 应该转移到哪个状态？
    j = dp[j][txt.charAt(i)];
    ...
}
```

可以这样理解：后者是在 txt 中匹配 pat，前者是在 pat 中匹配 pat[1..end]，状态 X 总是落后状态 j 一个状态，与 j 具有最长的相同前缀。




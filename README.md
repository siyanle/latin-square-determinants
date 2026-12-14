# 数值拉丁方的最小非零行列式

**奇数阶与偶数阶的统一分类**  
*The minimum nonzero absolute determinant of a Latin square of any order*

沈川 · [2542899172@qq.com](mailto:2542899172@qq.com)  
中文预印本 v1 · 2026 年 12 月 14 日 · 尚未经同行评审

[阅读论文（PDF，25 页）](./latin-squares-v1.pdf) · [下载复算程序与证书（ZIP）](./verification-v1.zip) · [文件校验值](./SHA256SUMS.txt)

## 主要结论

设 $L$ 是一个 $n$ 阶拉丁方，每行、每列都恰好包含整数 $1,2,\ldots,n$ 各一次。固定这些数值标号，令 $M_n$ 表示所有非奇异方阵 $L$ 的 $|\det L|$ 的最小值。

若 $s=n(n+1)/2$，则公共行列和保证 $s\gcd(n,s)$ 整除每一个行列式。本稿给出计算机辅助证明，说明哪些阶数能达到这一整除下界。

| 阶数 | 最小非零绝对值 $M_n$ |
| --- | --- |
| 奇数阶 | $n^2(n+1)/2$ |
| 除 4 和 6 外的偶数阶 | $n^2(n+1)/4$ |
| 4 阶 | $80$ |
| 6 阶 | $126$ |

奇数阶采用显式循环排列。对偶数阶，分别使用分块构造和保留拉丁性质的行交换，再用整数证书与解析估计衔接有限和无限区间。第 15 节汇总覆盖范围。第 25 页补充了奇数阶相关工作、两行投影和插值次数界等细节。

## 复算

解压证书包，进入解压后的目录，使用 Python 3.10 或更高版本，并保留断言。

```sh
cd verification-v1
python3 -m pip install -r requirements.txt
python3 verify_all.py
```

五组主检查分别为 `small`、`half`、`eight`、`twelve` 和 `four`。附录另可运行 `python3 fixed/verify.py` 和 `python3 fixed/construct.py --self-test`。各组的核验区间和预期输出见压缩包内的说明。无限区间的论证还需结合正文中的引理与估计阅读。

## English abstract

For an order-$n$ Latin square with symbols $1,\ldots,n$, let $M_n$ be the least nonzero absolute value of the determinant. The common row and column sum $s=n(n+1)/2$ implies that $s\gcd(n,s)$ divides every determinant. This preprint gives a computer-assisted proof that the bound is attained for all orders except four and six, where the minima are 80 and 126. The proof combines a circulant construction for odd orders with block matrices and row switches for even orders. The accompanying archive contains integer certificates and verification programs. The paper is in Chinese and has not been peer reviewed.

## 相关问题与版本

- [Peter 在 Mathematics Stack Exchange 提出的原问题](https://math.stackexchange.com/questions/886516/)
- [OEIS A308853](https://oeis.org/A308853)
- [OEIS A392338](https://oeis.org/A392338) 与 [Volkopat 的奇数阶循环情形证明记录](https://lefttosolve.com/p/oeis-a392338)

版本日期为文稿日期，公开时间以 GitHub 的仓库和发布记录为准。引用时请注明作者、题名、版本和相应的 GitHub 链接。

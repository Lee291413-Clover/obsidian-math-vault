---
tags:
- math
- 数学分析
- 类型/例题
- 细讲
出处: 数分.docx
原稿段: 142–145
同一原稿另引: '137'
理论块: 定积分理论
理论代码: I
aliases:
- "28 Catalan 常数与对数三角积分"
- "53 Catalan 常数与对数三角积分"
块内顺序: 53
块内总数: 62
知识大类: "积分计算与特殊函数"
大类序号: 6
专题: "对数三角积分与 Catalan 常数"
专题序号: 11
专题内顺序: 4
专题内总数: 5
顺序: 260
原稿链接: "[数分.docx](file:///C:/Users/djh/Desktop/%E7%AC%94%E8%AE%B0/%E6%95%B0%E5%88%86.docx)"
---

## proposition

Examples:

原稿第 5 至 8 题要求计算

$$
\begin{gathered}\int_0^{\pi/4}\ln\tan x\,dx,\qquad\int_0^{\pi/2}\ln(1+\sin x)\,dx,\\\int_0^{\pi/2}\frac{x\sin x}{1+\cos x}\,dx,\\\int_0^{\pi/4}\ln\sin x\,dx,\qquad\int_0^{\pi/4}\ln\cos x\,dx.\end{gathered}
$$

这里 $G=\int_0^1(\arctan t)/t\,dt$，也就是[[对数正弦积分与三个换元]]出现的 Catalan 常数。

## proof

**Step 1**

5\. 

$$
\int_{0}^{\pi/4} \ln\tan x\,dx\mathop{==}\limits^{t:=\tan x}\int_{0}^{1} \ln t\,d\arctan t\mathop{==}\limits^{\text{分部}}-G
$$

> [!note]- Remark
> 令 $t=\tan x$，分部积分得
>
> $$
> \begin{aligned}&\int_0^{\pi/4}\ln\tan x\,dx\\&\quad =[\ln t\,\arctan t]_0^1-\int_0^1\frac{\arctan t}t\,dt=-G.\end{aligned}
> $$
>
> 因 $t\downarrow0$ 时 $\arctan t\sim t$，边界项 $\ln t\,\arctan t$ 在 $0^+$ 处趋于零。

**Step 2**

6\. 

$$
\begin{aligned}&\int_{0}^{\pi/2}\ln(1+\sin x)dx=\int_{0}^{\pi/2}\ln(1+\cos x)dx\\&\quad =\int_{0}^{\pi/2}\ln(\sin x/\tan\frac{x}{2})dx=2G-\frac{\pi}{2}\ln2\end{aligned}
$$

> [!note]- Remark
> 先作区间反射将正弦换为余弦，再利用恒等式 $1+\cos x=\sin x/\tan(x/2)$ 拆分对数，并对后一项令 $t=x/2$，得
>
> $$
> \begin{aligned}&\int_0^{\pi/2}\ln(1+\cos x)\,dx\\&\quad =\int_0^{\pi/2}\ln\sin x\,dx-2\int_0^{\pi/4}\ln\tan t\,dt.\end{aligned}
> $$
>
> 前一项已在[[对数正弦积分与三个换元|对数正弦积分与三个换元]]中求出，后一项正是第 5 题。

**Step 3**

7\. 

$$
\begin{aligned}&\int_{0}^{\pi/2}\frac{x\sin x}{1+\cos x}dx=-\int_{0}^{\pi/2}\frac{x}{1+\cos x}d(1+\cos x)\\&\quad =--\int_{0}^{\pi/2} x\,d\ln (1+\cos x)\mathop{==}\limits^{\text{分部}}-\frac{\pi}{2}\ln2+2G\end{aligned}
$$

> [!note]- Remark
> 原稿第二等号后多写了一个负号，只需保留一个负号。因为 $\sin x/(1+\cos x)$ 恰为 $-\ln(1+\cos x)$ 的导数，分部积分即得
>
> $$
> \begin{aligned}&\int_0^{\pi/2}\frac{x\sin x}{1+\cos x}\,dx=[-x\ln(1+\cos x)]_0^{\pi/2}\\&\quad +\int_0^{\pi/2}\ln(1+\cos x)\,dx=2G-\frac\pi2\ln2.\end{aligned}
> $$

**Step 4**

8\. 

$$
\begin{aligned}&\left\{\begin{aligned}&\int_{0}^{\pi/4} \ln\sin x\,dx+\int_{0}^{\pi/4} \ln\cos x\,dx\mathop{==}\limits^{\text{区间平移}}\int_{0}^{\pi/2} \ln\sin x\,dx\\&\int_{0}^{\pi/4} \ln\sin x\,dx-\int_{0}^{\pi/4} \ln\cos x\,dx=\int_{0}^{\pi/4} \ln\tan x\,dx\end{aligned}\right.\\&\quad \Rightarrow\left\{\begin{aligned}&\int_{0}^{\pi/4} \ln\sin x\,dx=-\frac{\pi}{4}\ln2-\frac{1}{2}G\\&\int_{0}^{\pi/4} \ln\cos x\,dx=-\frac{\pi}{4}\ln2+\frac{1}{2}G\end{aligned}\right.\end{aligned}
$$

> [!note]- Remark
> 记 $S,C$ 分别为 $\ln\sin x$ 与 $\ln\cos x$ 在 $[0,\pi/4]$ 上的积分。作代换 $t=\pi/2-x$ 将 $C$ 化为 $\int_{\pi/4}^{\pi/2}\ln\sin t\,dt$，从而 $S+C=-\frac{\pi}{2}\ln2$；结合第 5 题的 $S-C=-G$，联立即可解出 $S$ 与 $C$。

## 证明的直观思路

第 5 题先认出 $d(\arctan t)$，通过分部积分消去对数即可直接得到 $G$；第 6 题通过三角恒等变换凑出第 5 题的 $\ln\tan$；第 7 题用分部积分退化回第 6 题；第 8 题则联立两个积分的和与差，将两者分别归结为已知结果。

## 复盘

在这组题里，$\ln\tan x$ 对应正弦与余弦对数之差，$\ln(\sin x\cos x)$ 则对应二者之和；只要算出这两个组合，就能分别解出两个目标积分。

在[[两个区间上的对数正切积分|两个区间上的对数正切积分]]中可以看到，仅仅改变积分上限，结果里的 $G$ 便会出现或消去。

## 应用和例子

若把 $\pi/4$ 改成 $\pi/12$，正切三倍角公式能把新积分重新表示为 $G$ 的倍数。这个端点出现在[[二次多项式的对数积分与 Catalan 常数|二次多项式的对数积分]]中。

> [[00 积分计算与特殊函数总览|06 · 积分计算与特殊函数]]　›　[[00 积分计算与特殊函数总览#11 · 对数三角积分与 Catalan 常数|对数三角积分与 Catalan 常数]]　·　专题内顺序 **04 / 05**

---
[[Catalan 常数的级数与积分|上一页]]　·　[[数学分析导读|数学分析导读]]　·　[[两个区间上的对数正切积分|下一页]]

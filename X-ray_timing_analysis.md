# X-ray timing analysis -- Focus on period searching

鲍通



时间序列：某次观测的光子到达时间 (event list的time column)：t1, t2, t3, t4 ······· tn

![image-20191226102219649](X-ray_timing_analysis/image-20191226102219649.png)

![image-20191226102226284](X-ray_timing_analysis/image-20191226102226284.png)



**注意：frame time带来的fake signal **

从最简单的情形开始, 单次观测，充分长的时间序列，无frame time，不考虑算法运行时间。(Unless you have high-quality light curve)

![image-20191226102428576](X-ray_timing_analysis/image-20191226102428576.png)

三种思路：

1.时间取bin，得到light curve ，做傅里叶变换

2.phase folding

3.时间上取bin，用函数对light curve作拟合（用三角函数则通常等价于1.）





## 三种思路寻找周期信号：

### 1. 时间取bin，得到light curve ，做傅里叶变换

傅里叶变换:


$$
\hat{g}(f) \equiv \int_{-\infty}^{\infty} g(t) e^{-2 \pi i f t} d t
$$

g(t)为每个bin中的cts rate
$$
\left.\mathcal{P}_{g} \equiv|\mathcal{F}| g |\right\rceil^{\prime}
$$
一般使用离散傅里叶变换:
$$
P_{S}(f)=\frac{1}{N}\left|\sum_{n=1}^{N} g_{n} e^{-2 \pi i f_{n}}\right|^{2}
$$

```python
from scipy.fftpack import fft,ifft
# or powspec in ftools.xronos 
```

缺陷很明显，来自于bin长度的限制



### 2. Phase folding

最简单的想法：由cost function衍生而来，取一个周期对所有光子进行相位折叠，而后对相位（0到1）取bin。

![image-20191226103054484](X-ray_timing_analysis/image-20191226103054484.png)

![image-20191226103100811](X-ray_timing_analysis/image-20191226103100811.png)

Question: How to evaluate the periodicity ???

即，定义一个适当的**cost** **function**来评估这个light curve的periodicity. 遍历你所需要的频域（起，始，resolution）得到最优解。



最直接的想法：计算phase-fold light curve与constant lc的差异经典的epoch folding 算法 (Leahy,1983)
$$
S=\sum_{j=1}^{n} \frac{\left(R_{j}-R\right)^{2}}{\sigma_{j}^{2}}
$$
![image-20191226103208478](X-ray_timing_analysis/image-20191226103208478.png)

对理想情况，光子数足够多，且源无长期光变，则S服从$χ_{(n-1)}^2$ 很容易，用卡方分布的概率密度函数来定义confidence level



### 3. 贝叶斯概率 (GL method) (Gregory & Loredo 1992) 

定义odds ratio 
$$
W_{m}(\omega, \phi)=\frac{N !}{n_{1} ! n_{2} ! \ldots n_{m} !}
$$


$n_i$为每个bin中的光子数，N为$\mathbf{sum} (n_i)$。易证， $n_i$ 偏离平均值越远，W越大

![image-20191226103556411](X-ray_timing_analysis/image-20191226103556411.png)

- 另一种思路的folding: 瑞利统计（$Z_m^2$ ） (Buccheri et al. 1983)

   只看一阶
$$
  Z_{1}^{2}=\frac{2}{N}\left\{\left[\sum_{j} \cos \phi\left(t_{j}\right)\right]^{2}+\left[\sum_{j} \sin \phi\left(t_{j}\right)\right]^{2}\right\}
$$
  易证， $Z_1^2$服从 $χ^2(2)$

![image-20191226103655776](X-ray_timing_analysis/image-20191226103655776.png)

- Least-squares fit: Lomb-scargle method (Lomb 1976; Scargle 1982 )

  
  $$
  \chi^{2}(f) \equiv \sum_{n}\left(y_{n}-y\left(t_{n} ; f\right)\right)^{2}
  $$

- $$
  P(f)=\frac{1}{2}\left[\hat{\chi}_{0}^{2}-\hat{\chi}^{2}(f)\right]
  $$



​	$y_n$为某个bin处的cts数（或cts-rate, magnitude)，$y(t_n,f)$ 为模型，where $χ_0^2$ is the nonvarying reference model. 

​	对于optical 数据而言，LS是最优方法？see: arXiv:1912.04602, How far can we trust published TESS periods?



​	[Stingray](https://github.com/StingraySoftware/stingray) 包含了傅里叶变换,瑞利统计($Z_2$ ), epoch folding:

![image-20191226104037528](X-ray_timing_analysis/image-20191226104037528.png)

​	**Note: 其中的simulation，Z2均为简化版**





## 总结:

### 问题

- **观测之间的****gap** **(focus)**
- Low cts-rate （尤其对非折叠算法）
- 频域的选取 （尼奎斯特采样定理与frame time的限制）
- Light curve形状 （可用GL method解决）
- 算法速度（尤其是epoch folding）
- ·········



### 对于非折叠型的算法（1,3)

**很容易从傅里叶变换中理解其限制**

$F_{obs}(t)=W(t) x F_{in}(t)$

$F_{obs}(w)=W(w) ⨂ F_{in}^{\ast}(w)$

And you can never recover $F_{in}(t)$ ! 

![image-20191226104444816](X-ray_timing_analysis/image-20191226104444816.png)



### 对于折叠型算法

**限制来源于不同****phase** **bin****的采样时间差异**， 如，对50ks的周期，则20ks的观测只能覆盖其中40%的phase。



但可以对不同的phase bin 做曝光时间修正，如epoch folding 和GL method(近似修正) 
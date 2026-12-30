reading Michael J. Landry&Mingda Li 《**Is time travel possible?**》2612.35835

# 1 Time travel and Entropy

闭合类时曲线（CTC）是一个曲线$x^{\mu}(\lambda)$，首先我们要求他类时，即其切向量$k^{\mu}=\frac{\mathrm{d}x^{\mu}}{\mathrm{d}\lambda}$满足
$$
g_{\mu\nu}k^{\mu}k^{\nu}<0
$$
同时闭合，即存在$L$使得
$$
x^{\mu}(\lambda+L) = x^{\mu}(\lambda)
$$
热力学似乎禁止CTC的存在，如果我们有熵$S(\lambda)$的话，热二要求
$$
\frac{\mathrm{d}S}{\mathrm{d}\lambda}\ge0
$$
而世界线闭合使得$S(L)=S(0)$，这使得必须有
$$
\frac{\mathrm{d}S}{\mathrm{d}\lambda}=0
$$
因此之前的人普遍认为，对于形成记忆、进行测量、生命活动等这些通常都涉及不可逆过程的事情，在CTC上不可能实现，而本文论证了这并不一定是对的。

作者主要的观点是，任意局部的熵增加不代表沿着路径熵增加，热二要求
$$
\nabla_{\mu}S^{\mu}\ge 0 
$$
其中$S^{\mu}$是熵流，则$\nabla_\mu S^\mu$是某个时空点附近的局域熵产生率，但是旅行者沿自己的路径所测量到的环境熵密度变化率$k^{\mu}\partial_{\mu}s$。旅行者完全可以在一个熵降低的路径上运动而不违反热力学第二定律。

对背景物质速度为$u^{\mu}$，满足$u_{\mu}u^{\mu}=-1$ ，定义背景物质局域静止系中的熵密度为$s = -u_{\mu}S^{\mu}$，于是旅行者的切向量可以分解为
$$
k^\mu=(-u_\nu k^\nu)u^\mu+k_\perp^\mu
$$
其中$u_{\mu}k_\perp^\mu=0$，于是旅行者观察到的熵密度变化率
$$
\frac{\mathrm{d}s}{\mathrm{d}\lambda}= \frac{\mathrm{d}x^{\mu}}{\mathrm{d}\lambda}\partial_{\mu}s=(-u_{\nu}k^{\nu})u^{\mu}\partial_{\mu}s+k^{\mu}_\perp\partial_{\mu}s
$$
因此在CTC上即便满足$\oint ds=0$，也不一定要求$u^{\mu}\partial_{\mu}s=0$，可以前后两项积分抵消。

作者进一步讨论了如何定义时间的“方向性”。如果直接定义时间箭头为某个全局熵函数的梯度
$$
e\propto \partial_{\mu}S
$$
则对于任意闭合曲线都有 $\oint \partial_{\mu}Sdx^{\mu}=0$。但作者提出，时间箭头应该理解为由背景物质不可逆过程所选出的局域未来方向，即一个类时方向场
$$
e^{\mu} = \pm u^{\mu}
$$
旅行者沿着热力学意义上的未来运动，当且仅当
$$
e_{\mu}k^{\mu}<0
$$
此时一个时空完全可以在每个点都明确区分未来和过去，却不存在一个在所有未来指向类时曲线上严格递增的全局时间坐标，而G$\ddot{o}$del宇宙就是这种情况。

# 2 G$\ddot{o}$del Universe and CTC

作者将CTC分为two-route CTC和one-way CTC两类。对于two-route来说，如果产生熵的物质本身沿着闭合世界线运动，那么熵必须在一圈之后回到初始值，若仍然允许非平衡过程，就需要在某些位置改变热力学时间箭头，使两段路径都从低熵状态通往高熵状态。虽然从度规上看它是一条闭合类时曲线，但是旅行者无法始终沿同一个热力学未来方向完成一圈。而对于one-way，背景物质自身的世界线并不闭合，而是不断穿过旅行者的闭合曲线，在这种情况下，每一个物质元都可以产生熵，旅行者沿整条曲线也可以始终满足$e_{\mu}k^{\mu}<0$，作者认为只有 one-way CTC 才满足真正的时间旅行所需要的热力学条件。

而G$\ddot{o}$del宇宙可以构造one route CTC，这是一种具有均匀旋转物质分布的爱因斯坦方程精确解，柱坐标系下
$$
ds^2=4a^2\big[ -(dt+\sqrt{2}\sinh^2r\,d\phi)^2+dr^2+\sinh^2r\cosh^2r\,d\phi^2 +dz^2 \big]
$$
其中$a$具有长度量纲，$\phi$满足$\phi\sim\phi+2\pi$。此时有
$$
8\pi G\rho = -2\Lambda =\frac{1}{a^2}
$$
如果背景尘埃速度为$u = \frac{1}{2a}\partial_t$，其固有时间为$\tau = 2at$，因此此时存在开放的物质世界线和闭合的旅行者世界线。

现在考虑$k=\partial_{\phi}$，此时
$$
\begin{aligned} k^\mu k_\mu &=g_{\phi\phi}\\ &=4a^2\left( -2\sinh^4r+\sinh^2r\cosh^2r \right)\\ &=4a^2\sinh^2r(1-\sinh^2r)
\end{aligned}
$$
对$\sinh r>1$时，此时$k^{\mu}k_{\mu}<0$，因此此时存在临界半径$r_c = \operatorname{arcsinh} 1\approx 0.8814$，在这个半径之外圆周运动的路径由类空变成类时。我们可以计算
$$
u_{\mu}k^{\mu}=-2\sqrt{2}a\sinh^2r<0
$$
旅行者沿这个圆周运动时，在每一个点都指向局域未来，此时允许旅行者沿局域未来方向完成一条闭合曲线。

作者进一步检验这个宇宙中是否可以存在一个处处满足热力学第二定律的非平衡过程，为此他们考虑一个守恒的$U(1)$电荷在背景尘埃中扩散。为此需要先简要回顾相对论性扩散理论，记化学势偏离平衡值的量为$\mu(x)$，电荷密度为
$$
n = \chi\mu
$$
其中$\chi$为susceptibility（这里定义为静态极化率），引入空间投影张量
$$
\Delta^{\mu\nu}=g^{\mu\nu}+u^\mu u^\nu
$$
显然$\Delta^{\mu\nu}u_{\nu}=0$，因此这个张量将四维时空中的方向投影到背景物质局域静止系的三维空间。作者定义电流为
$$
J^\mu=\chi\mu u^\mu -\sigma\Delta^{\mu\nu}\partial_\nu\mu
$$
在平直时空的物质静止系中取$u^{\mu}=(1,0,0,0)$时，电荷守恒方程化为
$$
\nabla_{\mu}J^{\mu} = \chi\partial_t\mu-\sigma\nabla^2\mu = 0
$$
扩散方程$\partial_t \mu = D\nabla^2 \mu$，其中$D=\frac{\sigma}{\chi}$。此时熵流为（$\beta=\frac{1}{T}$）
$$
S^\mu =-\frac12\beta\chi\mu^2u^\mu +\beta\sigma\mu\Delta^{\mu\nu}\partial_\nu\mu
$$
熵密度为
$$
s=-u_\mu S^\mu =-\frac12\beta\chi\mu^2
$$
这里写出的不是包含所有背景贡献的绝对熵，而是相对于平衡态的熵修正因此是负的，完整的熵密度
$$
s_{\mathrm{total}} =s_{\mathrm{eq}}-\frac12\beta\chi\mu^2
$$
因此随着扩散过程，熵从低于平衡态回到平衡态。同时可以直接利用电荷守恒计算熵流的散度，对
$$
S^{\mu} = -\frac12\beta\chi\mu^2u^\mu-\beta\mu J^{\mu}+\beta\chi\mu^2 u^{\mu} = \frac12\beta\chi\mu^2u^\mu-\beta\mu J^{\mu}
$$
由于背景速度$u^{\mu}$是Killing矢量$\nabla_{\mu}u^{\mu}=0$，因此
$$
\nabla_\mu S^\mu =\beta\chi\mu u^\mu\partial_\mu\mu-\beta J^\mu\partial_\mu\mu -\beta\mu\nabla_\mu J^\mu
$$
代入$J^{\mu}$有
$$
\nabla_\mu S^\mu =\beta\sigma\Delta^{\mu\nu} \partial_\mu\mu\partial_\nu\mu-\beta\mu\nabla_\mu J^\mu
$$
on-shell的时候，$\nabla_\mu S^\mu =\beta\sigma\Delta^{\mu\nu} \partial_\mu\mu\partial_\nu\mu\ge 0$，这是因为$\Delta^{\mu\nu}$在物质局域静止系中为
$$
\Delta^{\mu\nu} = \mathrm{diag}(0,1,1,1)
$$
所以$\Delta^{\mu\nu}\partial_\mu\mu\partial_\nu\mu =\lvert\nabla\mu\rvert^2\geq0$，因此无论G$\ddot{o}$del宇宙的全局因果结构如何，局域热力学第二定律仍然成立。
# 3 Example of a time travel

作者考虑了这样的世界线
$$
\phi = \lambda\quad t=t_0-\epsilon\lambda
$$
其中$\epsilon>0$，$r,z$不变。此时旅行者每绕角方向一圈，其空间坐标就恢复为原来的值，但是此时的坐标时间变成
$$
t_{final} = t_0-2\pi\epsilon
$$
因此他每一次重新遇到的是同一个物质，却是该物质更早的一个时刻。可以证明虽然不闭合，但此时仍然是类时曲线，对切向量
$$
k=\partial_\phi-\epsilon\partial_t
$$
代入G$\ddot{o}$del度规可以得到
$$
k^\mu k_\mu= 4a^2\left[ \sinh^2r\cosh^2r -(\sqrt2\sinh^2r-\epsilon)^2\right]
$$
和
$$
u_\mu k^\mu =-2a(\sqrt2\sinh^2r-\epsilon)
$$
结合$k^2<0$与$u_{\mu}k^{\mu}<0$两个条件，此时有
$$
0<\epsilon< \sinh r(\sqrt2\sinh r-\cosh r)
$$
若$\sinh r>1$，右侧严格大于0，存在这样的$\epsilon$。在这个过程中，假如绕一圈旅行者有$\Delta\lambda = 2\pi$，其固有时间变化量为
$$
\Delta\tau_{\mathrm{traveler}} =\int_0^{2\pi} \sqrt{-k^\mu k_\mu}\,d\lambda = 4\pi a\left[(\sqrt{2}\sinh^2 r-\epsilon)^2-\sinh^2r\cosh^2r\right]^{1/2}
$$
而物质经过的是
$$
\Delta\tau_{matter} = 2a\Delta t=-4\pi a\epsilon
$$

# 4 Discussion

这是非常简短的一篇小短文，其实人们早在1940s就知道Godel geodesic有闭合类时曲线的性质了，这篇文章主要的argument就是纠正一个问题：旅行者回到过去，是否必然违反热力学第二定律，而答案是不必然。这就意味着至少理论上携带未来的记忆穿越到过去是不被热力学定律阻止的。

但是这篇文章完全没有讨论全局因果性自洽问题，也没有讨论Hawking的时序保护猜想，不过至少在此我们可以说明局域热力学自洽性与全局因果自洽性是两个独立的问题，即使所有物理过程都满足局域熵增，旅行者仍然可能通过改变过去，破坏自己进行时间旅行的前提。

希望之后有一天，可以看到第二个问题也被解决，直至看到时间旅行的存在。

或许这样的文章正是时间旅行的hyperstition呢。
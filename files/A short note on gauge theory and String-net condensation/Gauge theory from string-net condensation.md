# Recall: $\mathbb{Z}_2$ spin liquid and string-net condensation on square lattice

What we need to design is a spin interaction that allow strong fluctuations that allow strong fluctuations of large closed string-nets, but forbid other types of fluctuations.

We can see a simplest model without string-net condensation
$$
H_J = -J\sum_{even}\sigma^x_i-J\sum_{odd}\sigma^y_i
$$
where even and odd is for $(-1)^{i_x+i_y}$ is 1 and -1. The ground is when all even are x direction and all odd are y direction.  Then we introduce a string operator 
$$
W(C) = \prod_C\sigma_i^{a_i}
$$
where $a_i=y$ if even and $a_i=x$ if odd. Of course, this model do not admits a string-net condensation, the ground states has no closed string loops, because they cost energy.

We can see another simplest model with string-net condensation
$$
H_U = -U\sum_{even}\hat{F}_i\qquad \hat{F}_i = \sigma^x_i\sigma^y_{i+x}\sigma^x_{i+x+y}\sigma^y_{i+y}
$$
using the same ground in the previous example, the previous ground state $|0\rangle$ is one of the ground, so does all closed string configurations. An open string state, however, has a $2U$ excitation.

But only these two terms are not enough, all terms commute, which is just a classical Hamiltonian does not fluctuate, we need to introduce
$$
H_g = -g\sum_{odd}\hat{F}_i
$$
there we gets the simplest model with string-net condensation
$$
H = H_U+H_J+H_g
$$


When $J=0$, the model is exactly soluble since $[\hat{F}_i,\hat{F}_j]=0$, all the eigenstates are labeled by $\pm 1$ as the eigenvalue of $\hat{F}_i$ on each plaquette, the energies are sum of eigenvalues of $\hat{F}_i$ weighted by $U$ and $g$.

For $U/J\in(-\infty,\infty)$ and $g/J\in(-\infty,\infty)$, we have a phase diagram with four string-net condensation phase and one phase without string-net condensation. The magnetic order phase without string-net condensation, and the $\mathbb{Z}_2$, $\mathbb{Z}_2$-flux, $\mathbb{Z}_2$-charge, $\mathbb{Z}_2$-flux-charge has same symmetry and different quantum order, both of them with string-net condensation.

In this model, there are three types of open strings. The $\mathbb{Z}_2$ electric open string ending at even plaquette with $\mathbb{Z}_2$ charged particles(T1) and the $\mathbb{Z}_2$ magnetic open string ending at odd plaquette with $\mathbb{Z}_2$ charged particles(T2). The component of these two is the T3 string with ending on links, the ending particles are emergent fermions.

# Classification of different string condensations by PSG

We move on to the 4 different string condensations phases by classifying them. They are easy to classify

|                            | U,g       | GS eigenvalue $(\hat{F}_{even},\hat{F}_{odd})$ | close string VEV $\langle W_1(C_1)\rangle,\langle W_2(C_2)\rangle$ |
| -------------------------- | --------- | ---------------------------------------------- | ------------------------------------------------------------------ |
| $\mathbb{Z}_2$             | $U>0,g>0$ | (+1,+1)                                        | $1,1$                                                              |
| $\mathbb{Z}_2$-flux        | $U>0,g<0$ | (+1,-1)                                        | $(-1)^{N_{odd}},1$                                                 |
| $\mathbb{Z}_2$-charge      | $U<0,g>0$ | (-1,+1)                                        | $1,(-1)^{N_{even}}$                                                |
| $\mathbb{Z}_2$-flux-charge | $U<0,g<0$ | (-1,-1)                                        | $(-1)^{N_{odd}},(-1)^{N_{even}}$                                   |

These four phases has same symmetry, so they are not distinguishable under the Landau paradigm, instead the PSG is introduced to distinguishe such quantum phases.

When closed-string-nets condense, the ends of open strings behave like independent particles. Consider the two particle states $|p_1p_2\rangle$ by the two endings of the T1 string, this is a energy eigenstate of $H_U+H_g$, we can add a term to the Hamiltonian
$$
H_t = t\sum_i(\sigma^x_i+\sigma^y_i)+t'\sum_i\sigma^z_i
$$
the t-term $t\sum_i(\sigma^x_i+\sigma^y_i)$ makes the $\mathbb{Z}_2$ charges to hop among the even plaquettes, the dynamics is described by the effective Hamiltonian in the two particle Hilbert space
$$
H = H(p_1)+H(p_2)
$$
the PSG is the symmetry group of the hopping Hamiltonian $H(p)$.

This PSG group can be different with the theory's symmetry group. But the latter strongly constrain the PSG group.

Noting that a string always has two ends, thus a physical state always has an even number of $\mathbb{Z}_2$ charge, the translation is 
$$
T^{(2)}_{xy}|p_1,p_2\rangle = e^{\theta_{xy}(p_1,p_2)}|p_1+x+y,p_2+x+y\rangle\\
T^{(2)}_{x\bar{y}}|p_1,p_2\rangle = e^{\theta_{x\bar{y}}(p_1,p_2)}|p_1+x-y,p_2+x-y\rangle
$$
Satisfying the algebra
$$
T^{(2)}_{xy}T^{(2)}_{x\bar{y}}=T^{(2)}_{x\bar{y}}T^{(2)}_{xy}
$$
The most general form of single-particle translations is given by $T_{xy}G_{xy}$ and $T_{x\bar{y}}G_{x\bar{y}}$, where the actions are defined as
$$
T_{xy}|p\rangle = |p+x+y\rangle\\
T_{x\bar{y}}|p\rangle = |p+x-y\rangle\\
G_{xy}|p\rangle = e^{i\phi_{xy}(p)}|p\rangle\\
G_{x\bar{y}}|p\rangle = e^{i\phi_{x\bar{y}}}|p\rangle
$$
In order for the direct product $T^{(2)}_{xy} = T_{xy}G_{xy}\otimes T_{xy}G_{xy}$ and $T^{(2)}_{x\bar{y}} = T_{x\bar{y}}G_{x\bar{y}}\otimes T_{x\bar{y}}G_{x\bar{y}}$ to reproduce the translation algebra , we require
$$
T_{xy}G_{xy}T_{x\bar{y}}G_{x\bar{y}} = T_{x\bar{y}}G_{x\bar{y}}T_{xy}G_{xy}
$$
or
$$
T_{xy}G_{xy}T_{x\bar{y}}G_{x\bar{y}} = -T_{x\bar{y}}G_{x\bar{y}}T_{xy}G_{xy}
$$
the operators $T_{xy}G_{xy}$ and $T_{x\bar{y}}G_{x\bar{y}}$ generate a group which is the PSG group. The group satisfying $T_{xy}G_{xy}T_{x\bar{y}}G_{x\bar{y}} = T_{x\bar{y}}G_{x\bar{y}}T_{xy}G_{xy}$ is the Z2A PSG and the group satisfying $T_{xy}G_{xy}T_{x\bar{y}}G_{x\bar{y}} = -T_{x\bar{y}}G_{x\bar{y}}T_{xy}G_{xy}$ is the Z2B PSG.

Generally, PSG is a extension of the symmetry group SG by
$$
PSG/IGG = SG
$$
where IGG is called the invariant gauge group. For this case, the SG is the translation group $\{1,T^{(2)}_{xy},T^{(2)}_{x\bar{y}},\cdots\}$ and the IGG is generated by $G_0|p\rangle = -|p\rangle$.

Now we compute the PSG of $H=H_U+H_g+H_t$ and prove that the different string-condensation phase belongs to different quantum phase. 

For generally $U\ne g$ there's two ground states, the $\hat{F}_{i}|_{i=odd}=1$ at $g>0$ and $\hat{F}_{i}|_{i=odd}=-1$ at $g<0$ , these two states have $x\pm y$ translation symmetry and no symmetry breaking. But the symmetry of $H(p)$ is different, consider the edge of T1 where is two electric particle, for $\hat{F}_{i}|_{i=odd}=1$ at $g>0$ there's no flux in odd plaquette and $H(p)$ has usual translation symmetry and invariant under Z2A PSG. For $\hat{F}_{i}|_{i=odd}=-1$ at $g<0$  there's $\pi$ flux through odd plaquettes and there's magnetic translation symmetry so the PSG is Z2B.

This can similarly applied to edge of T2 string, which is classified by $\hat{H}_i|_{i=even}$. Thus the 4 phases are classified by the sign of $U,g$.

When $U=g=V$, the Hamiltonian is
$$
H = H_t - V\sum_i\hat{F}_i
$$
This model has a larger translation symmetry generated by $\Delta i = x$ and $\Delta i = y$. Because of the enlarged symmetry group (SG), the quantum orders are characterized by a new PSG.

In this case, the single-particle states $|p\rangle$ live on all plaquettes, where even $p$ corresponds to a $\mathbb{Z}_2$ charge and odd $p$ corresponds to a $\mathbb{Z}_2$ vortex. A translation by $x$ or $y$ exchanges a $\mathbb{Z}_2$ charge and a $\mathbb{Z}_2$ vortex. Since the effective single-particle hopping Hamiltonian $H(p)$ only contains hops between even plaquettes or between odd plaquettes, it is invariant under two transformations:
$$
G_0|p\rangle = -|p\rangle, \qquad G_0'|p\rangle = (-1)^p|p\rangle
$$
Both satisfy $G_0 \otimes G_0 = G_0' \otimes G_0' = 1$ on physical two-particle states, so $(G_0, G_0')$ generate an enlarged IGG of $\mathbb{Z}_2 \times \mathbb{Z}_2$, with elements $\{1, -1, (-1)^p, -(-1)^p\}$.

Let $T_x G_x$ and $T_y G_y$ generate the single-particle translations by $x$ and $y$. The diagonal translations are composed as
$$
T_{xy}G_{xy} = T_y G_y T_x G_x, \qquad T_{x\bar{y}}G_{x\bar{y}} = (T_y G_y)^{-1} T_x G_x
$$
From the diagonal translation algebra obtained above, we have
$$
(T_{x\bar{y}}G_{x\bar{y}})^{-1}(T_{xy}G_{xy})^{-1}T_{x\bar{y}}G_{x\bar{y}}T_{xy}G_{xy} = \eta
$$
where $\eta = 1$ for the (Z2A, Z2A) state ($\hat{F}_i = 1$) and $\eta = -1$ for the (Z2B, Z2B) state ($\hat{F}_i = -1$). Meanwhile, since two-particle translations commute, $(T_y^{(2)})^{-1}(T_x^{(2)})^{-1}T_y^{(2)}T_x^{(2)} = 1$, the single-particle commutator must lie in the IGG:
$$
(T_y G_y)^{-1}(T_x G_x)^{-1}T_y G_y T_x G_x \in \mathrm{IGG}
$$
Only the choices $\pm \eta^p$ are consistent with the diagonal relation above, giving
$$
(T_y G_y)^{-1}(T_x G_x)^{-1}T_y G_y T_x G_x = \eta' \eta^p, \qquad \eta' = \pm 1
$$
Note that $\eta' = 1$ and $\eta' = -1$ do not yield different PSGs: if $T_x G_x$ is a symmetry of $H(p)$, so is $T_x G_x (-1)^p$, and the redefinition $G_x \to G_x (-1)^p$ flips the sign of $\eta'$. Therefore, $(G_0, G_0')$ and $(T_x G_x, T_y G_y)$ generate two distinct PSGs labeled by $\eta = \pm 1$:
- $V > 0$ ($|V| \gg t$): $\eta = 1$ PSG;
- $V < 0$ ($|V| \gg t$): $\eta = -1$ PSG.

## Different PSGs from the ends of different condensed strings

Still considering the $U = g = V$ translation-invariant model, we now fix a single ground state and examine the PSG for the ends of T3 strings. Since the ends of T3 strings are emergent fermions living on links $l$, their single-particle hopping Hamiltonian $H_f(l)$ can have a different PSG from $H(p)$.

To determine the fermion PSG, we compute the total hopping amplitude (flux) of a fermion around small closed loops:
1. **Around a site $i$**: The four hops are generated by $\sigma_i^y, \sigma_i^x, \sigma_i^y, \sigma_i^x$, giving a total amplitude $\sigma_i^y\sigma_i^x\sigma_i^y\sigma_i^x = -1$. Thus, a fermion hopping around a site always sees $\pi$-flux.
2. **Around a plaquette $p$** (with lower-left corner $i_0$): The four hops are generated by $\sigma_{i_0}^x, \sigma_{i_0+x}^y, \sigma_{i_0+x+y}^x, \sigma_{i_0+y}^y$, giving a total amplitude $\hat{F}_{i_0}$. Because $i_0$ is adjacent to the end of the T3 string, the local eigenvalue is flipped relative to the background: $\hat{F}_{i_0} = -\hat{F}_i = -\mathrm{sgn}(V)$. Hence the fermion sees $\pi$-flux around a plaquette for $V>0$ and zero flux for $V<0$.
3. **Around a unit square**: Defining the unit hops $l \to l+x$ as $l \to l+\frac{x}{2}-\frac{y}{2} \to l+x$ and $l \to l+y$ as $l \to l+\frac{x}{2}+\frac{y}{2} \to l+y$, hopping around a square $l \to l+x \to l+x+y \to l+y \to l$ decomposes into hopping around one site and one plaquette. The total amplitude is therefore
$$
(-1) \times \big(-\mathrm{sgn}(V)\big) = \mathrm{sgn}(V)
$$

Consequently, the single-particle translations $(T_x G_x, T_y G_y)$ of $H_f(l)$ satisfy
$$
(T_y G_y)^{-1}(T_x G_x)^{-1}T_y G_y T_x G_x = \mathrm{sgn}(V)
$$
Together with the IGG generator $G_0|l\rangle = -|l\rangle$, they generate the **fermion PSG**:
- $V > 0$ ($\mathrm{sgn}(V) = 1$): fermion Z2A PSG;
- $V < 0$ ($\mathrm{sgn}(V) = -1$): fermion Z2B PSG.

This agrees exactly with the fermion PSG derived via the slave-boson approach, showing that the PSG in slave-boson theory is precisely the symmetry group of the hopping Hamiltonian for the ends of condensed strings. Moreover, a single quantum-ordered ground state generally contains condensations of multiple types of strings, and the ends of each type (e.g., T1/T2 bosonic ends vs. T3 fermionic ends) carry their own distinct PSG.

# Massless Fermion and PSG in string-net condensed state

In this section, the author demonstrate that string-net condensation and PSG not only classifies quantum order but also obtains and protects massless Dirac fermions.

Firstly introduce the exact soluble spin-$\frac{1}{2}\frac{1}{2}$ model, with four Majorana fermions $\lambda^a_i,a=x,\bar{x},y,\bar{y}$  satisfying ($(\lambda^a_i)^2=1,(\lambda^a_i)^{\dagger}=\lambda^a_i$)
$$
\{\lambda^a_i,\lambda^b_j\} = 2\delta_{ab}\delta_{ij}
$$
and define the operators on links
$$\hat{U}_{i,i+x} = -i\lambda_i^x \lambda_{i+x}^{\bar{x}}, \qquad \hat{U}_{i,i+y} = -i\lambda_i^y \lambda_{i+y}^{\bar{y}},\qquad \hat{U}_{ij}=\hat{U}_{ji}$$
all operators commute with each other and the eigenvalue is $\pm1$, the Hamiltonian
$$H = g \sum_i \hat{F}_i + t \sum_i \left( i \hat{U}_{i,i+x} \psi_i^\dagger \psi_{i+x} + i \hat{U}_{i,i+y} \psi_i^\dagger \psi_{i+y} + \text{h.c.} \right)$$
where $\hat{F}_i = \hat{U}_{i,i_1}\hat{U}_{i_1,i_2}\hat{U}_{i_2,i_3}\hat{U}_{i_3,i}$ is a $\mathbb{Z}_2$ operator around a plaquette and $\psi_{1,i}=\frac{\lambda^x_i+i\lambda^{\bar{x}}_i}{2},\ \psi_{2,i}=\frac{\lambda^y_i+i\lambda^{\bar{y}}_i}{2}$. This Hamiltonian is soluble with the solution is
$$
|\{s_{ij}\},n\rangle
$$
where $n$ labels different degenerate common eigenstates. 

However, the author does not want a model that has microscopic fermionic d.o.f, they want a local bosonic d.o.f and fermionic emergence. So define $n_i = \psi^{\dagger}_{1,i}\psi_{1,i}+\psi^{\dagger}_{2,i}\psi_{2,i}+\psi^{\dagger}_i\psi_i$ as the fermion number of each site and the parity $D_i = (-1)^{n_i}$. Since the Hamiltonian changes fermion number evenly, we can restrict the model on $D_i=1$ (of course we can check $[H,D_i]=0$) which is the even number fermion subspace. The local physical Hilbert space is
$$
\mathcal H_i^{\mathrm{phys}} =\operatorname{span}\{ |000\rangle,|110\rangle,|101\rangle,|011\rangle \}
$$
which is two $spin-\frac{1}{2}$ d.o.f

To write the Hamiltonian explicitly in terms of bosonic operators, we introduce another two Majorana fermions
$$
\psi_i=\frac{\eta_{1,i}+i\eta_{2,i}}{2}.
$$
The important thing is that although a single Majorana fermion does not act within the physical Hilbert space, $\lambda^a_i\eta_{1,i}$ does. We have
$$
\gamma^a=-i\lambda^a\eta_1,\qquad
\{\gamma^a,\gamma^b\}=2\delta_{ab}.
$$
Since the local Hilbert space is four dimensional, we can choose
$$
\begin{aligned}
\gamma^x&=\sigma^x\otimes\sigma^x,&
\gamma^{\bar x}&=\sigma^y\otimes\sigma^x,\\
\gamma^y&=\sigma^z\otimes\sigma^x,&
\gamma^{\bar y}&=\sigma^0\otimes\sigma^y .
\end{aligned}
$$
The parity condition $(-1)^{n_i}=1$ implies
$$
\gamma^5=\gamma^x\gamma^{\bar x}\gamma^y\gamma^{\bar y}
=\lambda^x\lambda^{\bar x}\lambda^y\lambda^{\bar y}
=i\eta_1\eta_2,
$$
so we have the relations
$$
\lambda^a\eta_2=\gamma^a\gamma^5,\qquad
\lambda^a\lambda^b=\gamma^a\gamma^b\equiv\gamma^{ab}.
$$
Define $\gamma^{\pm,a}=\frac{1}{2}\gamma^a(1\mp\gamma^5)$, then $\lambda^a\psi^\dagger=i\gamma^{+,a}$ and $\lambda^a\psi=i\gamma^{-,a}$. Thus the Hamiltonian can be written as
$$
\begin{aligned}
H_{\frac12\frac12}={}&-g\sum_i\gamma_i^{yx}\gamma_{i+x}^{\bar xy}\gamma_{i+x+y}^{\bar y\bar x}\gamma_{i+y}^{x\bar y}\\
&+t\sum_i\left(\gamma_i^{+,x}\gamma_{i+x}^{-,\bar x}
+\gamma_i^{+,y}\gamma_{i+y}^{-,\bar y}+\text{h.c.}\right).
\end{aligned}
$$
This is really a local bosonic model, all the $\gamma$ matrices on different sites commute. The fermions we introduced before is only a way to solve this bosonic Hamiltonian.

Now consider the physical projection
$$
P=\prod_i\frac{1+D_i}{2}.
$$
This projection can be understood as a projection to the gauge invariant subspace, since $D_i$ generates the local $\mathbb{Z}_2$ gauge transformation on site $i$. For $G_i=\pm1$, we have
$$
\lambda_i^a\to G_i\lambda_i^a,\qquad
\psi_i\to G_i\psi_i,\qquad
\hat U_{ij}\to G_i\hat U_{ij}G_j.
$$
If we fix the eigenvalues $s_{ij}$ of $\hat U_{ij}$, the original interacting Hamiltonian becomes a free fermionic Hamiltonian
$$
H(\{s_{ij}\})=g\sum_i f_i+t\sum_i\left(is_{i,i+x}\psi_i^\dagger\psi_{i+x}+is_{i,i+y}\psi_i^\dagger\psi_{i+y}+\text{h.c.}\right).
$$
Suppose $|\{s_{ij}\},\Psi_n\rangle$ is an eigenstate of this Hamiltonian, then $P|\{s_{ij}\},\Psi_n\rangle$, if nonzero, is an eigenstate of our bosonic Hamiltonian with the same energy. We should note that the projection does not give different states for gauge equivalent configurations
$$
s_{ij}\sim \tilde s_{ij}=G_is_{ij}G_j,
$$
where the fermionic wave function should also be transformed correspondingly.

We can check that this indeed gives all the physical states. Consider a periodic lattice with $N$ sites, there are $2N$ links and $2^{2N}$ choices of $s_{ij}$. The gauge transformation has $2^N$ elements but the constant transformation $G_i=-1$ does not change $s_{ij}$, so there are $2^{N+1}$ gauge inequivalent choices of $s_{ij}$. For each such choice, the total parity of the $\psi_1,\psi_2$ fermions is fixed, we can only choose the same parity of total $\psi$ fermions in order to make the projection nonzero. So only half of the $2^N$ states of $\psi$ survive. The total number of physical states is
$$
2^{N+1}\times 2^{N-1}=4^N
$$
which is exactly what is required for a system with two spin-$\frac12$ d.o.f on each site.

## Physical properties of the spin model

We now go back to the question whether there is a string-net condensation in this model. Define the closed string operator
$$
W(C_{\mathrm{close}})=\prod_{ij\in C_{\mathrm{close}}}\hat U_{ij}.
$$
It acts within the physical Hilbert space since at each site on the closed string there are an even number of Majorana operators. Also it commutes with the Hamiltonian, and the ground states are eigenstates of $W(C_{\mathrm{close}})$ with eigenvalue $\pm1$. Thus we have condensation of closed strings, these strings corresponds to T3 strings in the previous section.

We can also define the open string operators
$$
\begin{aligned}
W(C_{\mathrm{open}})&=\lambda_{i_1}^a\hat U_{i_1i_2}\cdots\hat U_{i_{n-1}i_n}\lambda_{i_n}^b,\\
\widetilde W(C_{\mathrm{open}})&=\psi_{i_1}^\dagger\hat U_{i_1i_2}\cdots\hat U_{i_{n-1}i_n}\psi_{i_n}.
\end{aligned}
$$
We need extra fermionic operators on the endings to keep the whole operator gauge invariant. The ends of these two strings differ only by local bosonic operators. To see that the particles on the ends of $\widetilde W$ are really fermions, consider the hopping operator from $i$ to $j$
$$
t_{ji}=\psi_j^\dagger\hat U_{ji}\psi_i.
$$
Since $\hat U_{ij}$ commute with each other and with $\psi$, the hopping algebra is exactly the fermionic hopping algebra
$$
t_{jl}t_{kj}t_{ji}=-t_{ji}t_{kj}t_{jl},\qquad
[t_{ij},t_{kl}]=0\quad(i,j,k,l\ \text{all different}).
$$
This algebra determines the statistics of the particles without requiring a microscopic fermion Hilbert space.

For $g\gg |t|$ (noting that in this model the flux term is $+g\hat F_i$), the ground state has $\hat F_i=-1$. We can choose the gauge
$$
s_{i,i+x}=(-1)^{i_y},\qquad s_{i,i+y}=1
$$
which gives a $\pi$ flux on every plaquette. Because of $(-1)^{i_y}$, the hopping in momentum space connects $\psi_k$ and $\psi_{k+Q_y}$, where $Q_y=(0,\pi)$. In the reduced Brillouin zone $-\pi<k_x\leq\pi,\ -\pi/2<k_y\leq\pi/2$, we define
$$
\Psi_k=\begin{pmatrix}\psi_k\\\psi_{k+Q_y}\end{pmatrix},\qquad
H_{\mathrm{hop}}=\sum_k\Psi_k^\dagger\Gamma(k)\Psi_k .
$$
Using the Fourier convention $\psi_i=\frac1{\sqrt N}\sum_ke^{-ik\cdot i}\psi_k$, we have
$$
\Gamma(k)=2t\left(\sin k_x\,\sigma^x+\sin k_y\,\sigma^z\right),
\qquad E_k=\pm2|t|\sqrt{\sin^2 k_x+\sin^2 k_y}.
$$
There are two nodes $k=(0,0),(\pi,0)$. Expanding around each node, the Hamiltonian is linear in momentum, which gives us two massless two-component Dirac fermions in $2+1$D.

This model also has gapped $\mathbb{Z}_2$ gauge flux excitations by flipping $\hat F_i=-1$ to $\hat F_i=1$. For the emergent fermion, such excitation is an extra $\pi$ flux. Thus the low energy effective theory of this local bosonic model is two massless Dirac fermions coupled to a $\mathbb{Z}_2$ gauge field.

## Projective symmetry and massless fermions

But what is the reason for the fermions being massless? In the above simple Hamiltonian it is clear that the dispersion has two nodes, but what if we add other hopping terms to the Hamiltonian? What the author wants to prove is that certain PSGs forbid the mass term without fine tuning the parameters in the hopping Hamiltonian.

The physical model has translation symmetry $T_x,T_y$. The parity $P_x:x\to-x$ itself is not a symmetry, but the combination $\gamma_{P_x}P_x$ is a symmetry, where $\gamma_{P_x}$ is an internal rotation which exchanges $\lambda^x\leftrightarrow\lambda^{\bar x}$ and $\psi\leftrightarrow\psi^\dagger$. Similarly we have $\gamma_{P_y}P_y$.

In the fermion hopping Hamiltonian with our choice of $s_{ij}$, these transformations need an additional gauge transformation in order to be symmetry transformations. We compute them to be
$$
G_x(i)=1,\qquad G_y(i)=(-1)^{i_x},\qquad
G_{P_x}(i)=(-1)^{i_x},\qquad G_{P_y}(i)=(-1)^{i_y}.
$$
For example, translation in $y$ changes the sign of all the hoppings in $x$ direction, but the gauge transformation $G_y(i)=(-1)^{i_x}$ changes the sign back. These transformations together with $G_0:\psi_i\to-\psi_i$ generates the PSG.

Now add general open string operators to the bosonic Hamiltonian
$$
\delta H=\sum_{C_{ij}}\left(t(C_{ij})\widetilde W(C_{ij})+\text{h.c.}\right).
$$
As long as the perturbation is not too large, the ground state still belongs to the $\pi$ flux sector. Within this sector the new hopping Hamiltonian is
$$
H=\sum_{i,j}\chi_{ij}\psi_i^\dagger\psi_j,\qquad \chi_{ji}=\chi_{ij}^*.
$$
The point is that $\chi_{ij}$ is not arbitrary, it should satisfy the PSG. From the invariance under $G_xT_x,G_yT_y$ we have
$$
\chi_{i,i+m}=(-1)^{i_y m_x}\chi_m.
$$
Define two functions
$$
\epsilon_0(k)=\sum_{m_x\,\mathrm{even}}e^{ik\cdot m}\chi_m,
\qquad
\epsilon_1(k)=\sum_{m_x\,\mathrm{odd}}e^{ik\cdot m}\chi_m
$$
(here use the Fourier convention in the original paper), then the hopping Hamiltonian in the momentum space has the form
$$
\Gamma(k)=
\begin{pmatrix}
\epsilon_0(k)&\epsilon_1(k+Q_y)\\
\epsilon_1(k)&\epsilon_0(k+Q_y)
\end{pmatrix}.
$$
Of course from the definition we have $\epsilon_0(k+Q_x)=\epsilon_0(k),\epsilon_1(k+Q_x)=-\epsilon_1(k)$.

Now we use the two parity symmetries. Noting that under $\psi_i\to\psi_i^\dagger$, the hopping $\psi_i^\dagger\psi_j$ becomes $-\psi_j^\dagger\psi_i$ (up to a constant for $i=j$), the invariance under $G_{P_x}\gamma_{P_x}P_x$ and $G_{P_y}\gamma_{P_y}P_y$ requires
$$
\begin{aligned}
\chi_{-P_xm}&=-(-1)^{m_xm_y+m_x}\chi_m,\\
\chi_{-P_ym}&=-(-1)^{m_xm_y+m_y}\chi_m.
\end{aligned}
$$
For $m_x$ even, the first equation is simply $\chi_{(m_x,-m_y)}=-\chi_m$, so $\epsilon_0(k_x,0)=\epsilon_0(k_x,\pi)=0$. For $m_x$ odd, the second equation is $\chi_{(-m_x,m_y)}=-\chi_m$, so $\epsilon_1(0,k_y)=\epsilon_1(\pi,k_y)=0$.

Thus independent of the details of the hopping terms we have
$$
\Gamma(0)=\Gamma(Q_x)=0.
$$
The two nodes cannot be gapped out by such symmetric perturbations. For a generic hopping Hamiltonian around the original one, we still have two massless Dirac fermions. This is the main result of this section, the masslessness of fermions is protected by the projective symmetry associated with the string-net condensation, instead of the symmetry breaking as in the case of massless Nambu-Goldstone bosons.

# Massless fermions and string-net condensation on cubic lattice

The above model can be generalized directly to 3D by introducing six Majorana fermions $\lambda^a$, $a=x,\bar x,y,\bar y,z,\bar z$, and a complex fermion $\psi$. We introduce another link operator $\hat U_{i,i+z}=-i\lambda_i^z\lambda_{i+z}^{\bar z}$, and the Hamiltonian
$$
H_{\frac12\frac12\frac12}=g\sum_p\hat F_p+t\sum_{i,a=x,y,z}\left(i\hat U_{i,i+a}\psi_i^\dagger\psi_{i+a}+\text{h.c.}\right),\qquad
\hat F_p=\prod_{ij\in\partial p}\hat U_{ij}.
$$
Here $p$ is any square face of the cubic lattice. We have four complex fermions on each site, so the fermionic Hilbert space is 16 dimensional, while the even parity physical Hilbert space is 8 dimensional, which corresponds to three spin-$\frac12$ d.o.f.

The model is soluble in exactly the same way as before. For $g\gg |t|$, we have $\pi$ flux on every plaquette, with two four-component massless Dirac fermions coupled to $\mathbb{Z}_2$ gauge field as its low energy effective theory. We will see the explicit dispersion in the following model. We have now obtained massless fermions in $3+1$D, but the $\mathbb{Z}_2$ gauge field is gapped, so what we still need to obtain is a massless $U(1)$ gauge boson.

# Artificial light and artificial massless electron on cubic lattice

## 3D rotor model and artificial light

Consider a rotor on each link of the cubic lattice, described by its angular variable $\hat\theta_{ij}$ and angular momentum $S^z_{ij}\in\mathbb Z$. Since we give a direction to each link, we define $\hat\theta_{ij}=-\hat\theta_{ji}$ and $S^z_{ij}=-S^z_{ji}$. A string configuration is described by the value of $S^z_{ij}$ on each link. We define the Hamiltonian
$$
H_{\mathrm{rotor}}=U\sum_i\left(\sum_{a=\pm x,\pm y,\pm z}S^z_{i,i+a}\right)^2
+\frac{J}{2}\sum_{i,a}(S^z_{i,i+a})^2+g_1\sum_p\cos\hat\Phi_p,\qquad
\hat\Phi_p=\sum_{ij\in\partial p}\hat\theta_{ij}.
$$
The first term can be understood as an energy cost of the ending of strings, since $\sum_a S^z_{i,i+a}$ measures whether there is a net string coming out of a site $i$. The J-term is the tension of the string, the $g_1$-term changes the strings by adding or removing a small closed string around a plaquette.

For $J=g_1=0$ and $U>0$, one of the ground states is the no-string state $|0\rangle$ with all $S^z_{ij}=0$. Define the string operator
$$
W_{U(1)}(C)=\prod_{ij\in C}e^{i\hat\theta_{ij}}.
$$
This creates a unit of oriented string along $C$ (the sign of the angular momentum changed depends on the orientation convention). If $C$ is a closed string, $W_{U(1)}(C)$ commutes with the U-term, so all closed string configurations are degenerate ground states. In other words, the ground states satisfy the constraint
$$
\sum_a S^z_{i,i+a}=0.
$$
We recognize this is just the Gauss's law of $U(1)$ gauge theory.

There is also another representation of these ground states. We first take the common eigenstate of all $\hat\theta_{ij}$, denoted by $|\{\theta_{ij}\}\rangle$, and then project to the subspace which satisfy the Gauss's law. The transformation generated by
$$
G(\{\phi_i\})=\exp\left(i\sum_i\phi_i\sum_a S^z_{i,i+a}\right)
$$
changes the link angle by a gradient, $\theta_{ij}\to\theta_{ij}+\phi_i-\phi_j$, with a corresponding choice of sign of $\phi_i$. Thus two gauge equivalent configurations give the same physical state
$$
P|\{\theta_{ij}\}\rangle=P|\{\theta_{ij}+\phi_i-\phi_j\}\rangle.
$$

Now turn on $g_1$ but still set $J=0$. The energy of $P|\{\theta_{ij}\}\rangle$ is $g_1\sum_p\cos\Phi_p$, which only depends on the gauge invariant plaquette flux. The $g_1$-term makes the closed strings fluctuate, while $J=0$ means there is no cost for length of strings, so we have a condensation of the closed $U(1)$ string-nets.

When $J\ne0$, $\theta_{ij}$ is no longer just a fixed configuration but a dynamical variable. In the weak coupling phase, for $g_1<0$ the flux fluctuates around $\Phi_p=0$, expanding
$$
g_1\cos\hat\Phi_p\simeq g_1+\frac{|g_1|}{2}\hat\Phi_p^2.
$$
Comparing this with the Hamiltonian of the electromagnetic field, we can identify $S^z_{ij}$ as the electric field on links, $\theta_{ij}$ as the gauge potential and $\Phi_p$ as the magnetic flux on plaquettes. The low energy effective theory is the Maxwell theory, where the photon is the collective fluctuation of these closed string-nets (in the deconfined Coulomb phase, not for arbitrary $J/g_1$).

## (Quasi-)exact soluble QED on cubic lattice

What we need to do next is to mix the previous rotor model with the spin-$\frac12\frac12\frac12$ model in such a way that the massless Dirac fermions carries a $U(1)$ charge. We can directly write down the Hamiltonian
$$
\begin{aligned}
H_{\mathrm{QED}}={}&U\sum_i\left(\psi_i^\dagger\psi_i+\sum_a S^z_{i,i+a}\right)^2
+\frac J2\sum_{i,a}(S^z_{i,i+a})^2\\
&+g_1\sum_p\cos\hat\Phi_p+g\sum_p\hat F_p\\
&+t\sum_{i,a=x,y,z}\left(ie^{i\hat\theta_{i,i+a}}\hat U_{i,i+a}\psi_i^\dagger\psi_{i+a}+\text{h.c.}\right).
\end{aligned}
$$
Notice the differences with the previous models, we change the constraint from the no-ending condition to
$$
\hat N_i=\psi_i^\dagger\psi_i+\sum_a S^z_{i,i+a}=0
$$
which is the Gauss's law in the presence of matter, and the fermion hopping now contains both $U(1)$ and $\mathbb Z_2$ link variables. We use the orientation convention in which $e^{i\hat\theta_{ij}}$ lowers $S^z_{ij}$ in this formula, so that the change of electric flux cancels the change of fermion number at the two sides of a link. Thus $[\hat N_i,H_{\mathrm{QED}}]=0$. The even fermion parity constraint on each site is still required to make the model local bosonic.

For $J=0$, the model is again exact soluble. Firstly set $U=0$, we find the common eigenstates $|\{\theta_{ij},s_{ij}\},n\rangle$ of all $\hat\theta_{ij},\hat U_{ij}$. In each sector we have a free fermion Hamiltonian
$$
H_{\mathrm{hop}}=g_1\sum_p\cos\Phi_p+g\sum_pf_p+
t\sum_{i,a=x,y,z}\left(ie^{i\theta_{i,i+a}}s_{i,i+a}\psi_i^\dagger\psi_{i+a}+\text{h.c.}\right).
$$
We can diagonalize it to find the fermionic wave functions $|\{\theta_{ij},s_{ij}\},\Psi_n\rangle$ and the corresponding energy $E(\{\theta_{ij},s_{ij}\},n)$.

Secondly, we turn on U-term, since it commute with the Hamiltonian, we project the previous eigenstates to the subspace of fixed $\hat N_i=N_i$ and obtain the eigenstates for $J=0,U\ne0$ (also with even fermion parity)
$$
P_{\{N_i\}}|\{\theta_{ij},s_{ij}\},\Psi_n\rangle,\qquad
E=U\sum_iN_i^2+E(\{\theta_{ij},s_{ij}\},n).
$$
For large positive U, only the $N_i=0$ sector is relevant at low energy. Strictly speaking, for the sign convention and periodic lattice here $\sum_i\hat N_i=\sum_i\psi_i^\dagger\psi_i$, so one needs a compensating background charge (or the corresponding normal ordering of fermion number) to discuss a neutral state with the Dirac bands filled to zero energy. In the following we consider the neutral Dirac vacuum.

If we take $-g_1\gg |t|$ and $g\gg |t|$, the lowest energy configurations are expected to have $\Phi_p=0$ and $f_p=-1$. We can choose
$$
\theta_{i,i+a}=0,\qquad
s_{i,i+x}=1,\qquad s_{i,i+y}=(-1)^{i_x},\qquad s_{i,i+z}=(-1)^{i_x+i_y}.
$$
We can easily check that the flux is $-1$ for every type of square face. At $J=0$, for contractible closed strings in this ground state we have
$$
W_{U(1)}(C_{\mathrm{close}})=1,\qquad
W(C_{\mathrm{close}})=(-1)^{N_p}
$$
as eigenvalues, where $N_p$ is the number of plaquettes spanning the string. Thus there are two types of closed string condensations in the same ground state.

Now compute the dispersion of the fermions in this background. Since the hopping Hamiltonian connects $k,k+Q_x,k+Q_y,k+Q_x+Q_y$, we define
$$
\Psi_k=\begin{pmatrix}\psi_k\\\psi_{k+Q_x}\\\psi_{k+Q_y}\\\psi_{k+Q_x+Q_y}\end{pmatrix},\qquad
\Gamma(k)=2t\left(\Gamma_1\sin k_x+\Gamma_2\sin k_y+\Gamma_3\sin k_z\right)
$$
with the Fourier convention giving the positive overall sign. We have
$$
\Gamma_1=\tau^0\otimes\tau^3,\qquad
\Gamma_2=\tau^3\otimes\tau^1,\qquad
\Gamma_3=\tau^1\otimes\tau^1.
$$
(The original paper uses an equivalent ordering of the four components.) Note that $\{\Gamma_i,\Gamma_j\}=2\delta_{ij}$, so
$$
\Gamma(k)^2=4t^2(\sin^2k_x+\sin^2k_y+\sin^2k_z)\mathbf 1_4
$$
and the dispersion is
$$
E(k)=\pm2|t|\sqrt{\sin^2k_x+\sin^2k_y+\sin^2k_z}.
$$
Both the positive and the negative branch have two-fold degeneracy since $\Gamma(k)$ is traceless and its square is proportional to identity. The reduced Brillouin zone is $-\pi/2<k_x,k_y\leq\pi/2$ and $-\pi<k_z\leq\pi$, so again there are only two nodes $k=0,Q_z=(0,0,\pi)$. Expanding around the two nodes gives us two four-component massless Dirac fermions.

After including the gauge fluctuations around the background, the fermions couples to both the $U(1)$ and the $\mathbb Z_2$ gauge fields with unit charge. At low energy the $\mathbb Z_2$ gauge flux excitations are gapped, the remaining gapless d.o.f are described by
$$
\mathcal L=\sum_{I=1}^2\bar\psi_I\left(i\gamma^0D_0+iv_f\gamma^iD_i\right)\psi_I
+\frac{C}{Jl_0}\mathbf E^2-l_0|g_1|\mathbf B^2+\cdots
$$
where $D_\mu=\partial_\mu+ia_\mu$, $l_0$ is the lattice constant, and $C$ is a positive constant of order 1. Thus we obtain QED with two families of Dirac fermions (and an extra $\mathbb Z_2$ gauge sector) from a local bosonic model.

Note that the velocity of fermion $v_f=2l_0|t|$, while the velocity of light $c_a\sim l_0\sqrt{J|g_1|}$, they are not necessarily the same, thus the Lorentz symmetry is not automatically obtained.

Another subtle thing is that the U(1) string-net at finite J is not exactly condensed in the sense of a constant large-loop VEV after removing a perimeter factor. The closed string operator is just a Wilson loop in the effective $U(1)$ gauge theory. In the Coulomb phase, for a large loop we have
$$
\langle W_{U(1)}(C_{\mathrm{close}})\rangle\sim A(C)e^{-L_C/\xi}
$$
where $A(C)$ depends on the shape of the loop even in the large-loop limit. This is different from an exact condensation. The author compares it with the algebraic long range order, but it still gives us massless gauge boson.

## Emerging chiral symmetry from PSG

In the above effective theory, both the photon and the electron are massless. After introducing the interaction between them, however, can we still say that the electron is massless? For photon the masslessness is protected by the $U(1)$ gauge invariance. Usually for the masslessness of fermion we have a chiral symmetry
$$
\psi_I\to e^{i\alpha\gamma^5}\psi_I,\qquad \gamma^5=i\gamma^0\gamma^1\gamma^2\gamma^3
$$
which forbids the mass term $m\bar\psi_I\psi_I$. However, our model is a lattice model and there is no such exact chiral symmetry on the lattice.

To see this, we note that in terms of the four-component $\Psi_k$, a matrix representing the continuum $\gamma^5$ is proportional to $\Gamma_1\Gamma_2\Gamma_3$. In our ordering of the four components we have
$$
\Psi_{k+Q_x}=(\tau^0\otimes\tau^1)\Psi_k,\qquad
\Psi_{k+Q_y}=(\tau^1\otimes\tau^0)\Psi_k.
$$
However $\Gamma_1\Gamma_2\Gamma_3$ is proportional to $\tau^2\otimes\tau^3$, which does not commute with the two matrices. Thus a global chiral transformation with this generator is not well defined in the whole reduced Brillouin zone. The continuum theory has chiral symmetry but the lattice theory does not necessarily have such symmetry.

The reason for masslessness here is similar with the 2D model, we still have the translation and parity symmetries realized projectively. Let $P_x,P_y,P_z$ be reflections of the corresponding coordinate, the physical parity transformation is $\gamma_{P_a}P_a$, where $\gamma_{P_a}$ exchanges $\lambda^a$ and $\lambda^{\bar a}$ and transforms $\psi\leftrightarrow\psi^\dagger$. Also the exchanges between two coordinates $P_{xy},P_{yz},P_{zx}$ followed by the corresponding exchanges between the Majorana fermions are symmetries. However, we will see that the latter symmetries are not necessary to protect the nodes.

In our gauge choice for the $\pi$ flux, the corresponding gauge transformations are
$$
\begin{aligned}
G_x(i)&=(-1)^{i_y+i_z},&G_y(i)&=(-1)^{i_z},&G_z(i)&=1,\\
G_{P_x}(i)&=(-1)^{i_x},&G_{P_y}(i)&=(-1)^{i_y},&G_{P_z}(i)&=(-1)^{i_z}.
\end{aligned}
$$
Together with $G_0:\psi_i\to-\psi_i$ they generate the relevant PSG. We can again introduce a more general hopping in the Hamiltonian through the open strings
$$
\widetilde W_{U(1)}(C_{ij})=\psi_i^\dagger\left(\prod_{lm\in C_{ij}}e^{i\hat\theta_{lm}}\hat U_{lm}\right)\psi_j .
$$
For $J=0$ the perturbed Hamiltonian is still soluble. We follow the previous discussion and write the hopping Hamiltonian in the given background as $H=\sum_{ij}\chi_{ij}\psi_i^\dagger\psi_j$. From translational PSG we have
$$
\chi_{i,i+m}=(-1)^{i_x(m_y+m_z)+i_y m_z}\chi_m.
$$
This time we need four Fourier functions instead of two:
$$
\epsilon_{\alpha\beta}(k)=
\sum_{\substack{m_y+m_z\equiv\alpha\pmod 2\\m_z\equiv\beta\pmod 2}}
e^{ik\cdot m}\chi_m,\qquad \alpha,\beta=0,1.
$$
The hopping matrix in momentum space is then
$$
\Gamma(k)=
\begin{pmatrix}
\epsilon_{00}(k)&\epsilon_{10}(k+Q_x)&\epsilon_{01}(k+Q_y)&\epsilon_{11}(k+Q_x+Q_y)\\
\epsilon_{10}(k)&\epsilon_{00}(k+Q_x)&\epsilon_{11}(k+Q_y)&\epsilon_{01}(k+Q_x+Q_y)\\
\epsilon_{01}(k)&\epsilon_{11}(k+Q_x)&\epsilon_{00}(k+Q_y)&\epsilon_{10}(k+Q_x+Q_y)\\
\epsilon_{11}(k)&\epsilon_{01}(k+Q_x)&\epsilon_{10}(k+Q_y)&\epsilon_{00}(k+Q_x+Q_y)
\end{pmatrix}.
$$
To show the existence of massless fermions we want to prove $\Gamma(k)=0$ at $k=0$ and $k=Q_z$.

The PSG of parity gives us the relations (same calculation as in the 2D case)
$$
\chi_{-P_a m}=-(-1)^{m_xm_y+m_ym_z+m_zm_x+m_a}\chi_m,
\qquad a=x,y,z .
$$
We can see why this forbids the mass term in a simpler way. Divide the $m$ in the sum into eight subsets according to whether each of $m_x,m_y,m_z$ is even or odd. For any such subset, there is always an $a$ that satisfies
$$
m_xm_y+m_ym_z+m_zm_x+m_a=0\pmod 2.
$$
For example, if only one of $m_x,m_y,m_z$ is odd, we choose one of the two even components; if two of them are odd, we choose one of the odd components. If all are even or all are odd the equation is also satisfied. Thus on each subset we have $\chi_{-P_am}=-\chi_m$ for at least one $a$.

For $k=\alpha_xQ_x+\alpha_yQ_y+\alpha_zQ_z$ with $\alpha_a=0,1$, the exponential $e^{ik\cdot m}$ is only dependent on the parity of each component of $m$ and hence invariant under $m\to-P_am$. This means the contribution of each subset to the Fourier sum vanishes. Therefore
$$
\epsilon_{\alpha\beta}(\alpha_xQ_x+\alpha_yQ_y+\alpha_zQ_z)=0
$$
for any of these indices. Thus
$$
\Gamma(0)=\Gamma(Q_z)=0.
$$
Again, these conditions do not depend on the values of the hopping parameters. For small symmetric perturbations around the original model, we always have two massless four-component Dirac fermions. The role of lattice PSG here is similar to the role of chiral symmetry in the continuum field theory. Although there is no exact chiral symmetry in the microscopic model, the low energy fermion mass terms are forbidden by the PSG.

In the presence of dynamical gauge field, if the ground state still has the same quantum order, the effective fermion bilinear terms generated by integrating out high energy modes should also respect this PSG. So the author argues that radiative corrections cannot give an additive mass to our fermions. This does not mean that all nonperturbative phenomena of the interacting theory are forbidden, e.g. the argument assumes the same quantum ordered state and no spontaneous breaking of the relevant symmetry.

# QED and QCD from a bosonic model on cubic lattice

Now what we got is a $U(1)$ gauge theory with massless fermions, the next thing is to generalize to a non-Abelian gauge theory. In this section the author used a different bosonic model to obtain both $U(1)$ and $SU(3)$ gauge fields with quarks and leptons.

We define the bosonic Hilbert space using a fermion representation with
$$
\lambda_i^a\quad(a=1,\cdots,N_f),\qquad
\psi_i^{n\alpha}\quad(n=1,\cdots,2N_f,\ \alpha=1,2,3).
$$
Here $\lambda$ transforms under a global $SU(N_f)$ and $\psi$ under a global $SU(2N_f)$ and a local $SU(3)$ color group. The physical states are defined by the constraints
$$
\left(\lambda_i^{a\dagger}\lambda_i^a\delta^{\alpha\beta}
+\psi_i^{n\alpha\dagger}\psi_i^{n\beta}
-\frac32N_f\delta^{\alpha\beta}\right)|\Phi_{\mathrm{phys}}\rangle=0
$$
on each site, with $N_f$ even and repeated indices $a,n$ summed. The traceless part of this constraint requires the color singlet condition, while taking the trace gives
$$
3n_{\lambda,i}+n_{\psi,i}=\frac92N_f.
$$
We note that the local operators acting within this Hilbert space have even fermion parity, so the physical model is again a local bosonic model. In particular the physical operators given in the paper are
$$
\begin{aligned}
S_i^{mn}&=\psi_i^{m\alpha\dagger}\psi_i^{n\alpha}
-\frac{\delta^{mn}}{2N_f}\psi_i^{l\alpha\dagger}\psi_i^{l\alpha},\\
M_i^{ab}&=\lambda_i^{a\dagger}\lambda_i^b
-\frac{\delta^{ab}}{N_f}\lambda_i^{c\dagger}\lambda_i^c,\\
\Gamma_i^{a,lmn}&=\lambda_i^{a\dagger}\psi_i^{l\alpha}\psi_i^{m\beta}\psi_i^{n\gamma}\epsilon_{\alpha\beta\gamma}.
\end{aligned}
$$
Especially the last operator creates one $\lambda$ fermion and annihilates three $\psi$ fermions, thus conserves $3n_\lambda+n_\psi$. This is how the two types of fermions are related in the physical Hilbert space.

The bosonic Hamiltonian is
$$
H=\frac{J_1}{N_f}\sum_{\langle ij\rangle}S_i^{mn}S_j^{nm}
+\frac{J_2}{N_f}\sum_{\langle ij\rangle}M_i^{ab}M_j^{ba}
+\frac{J_3}{N_f^3}\sum_{\langle ij\rangle}\left(\Gamma_i^{a,lmn}\Gamma_j^{a,lmn\dagger}+\text{h.c.}\right).
$$
Firstly set $J_3=0$. If we write it in terms of fermion operators, the first two terms are four fermion interactions. The paper rewrites them in the hopping channel, suppressing density terms. Strictly, the local constraint only fixes $3n_\lambda+n_\psi$, not both occupations separately, so the density terms need to be treated consistently for an exact rewriting. In the hopping channel we introduce auxiliary fields $u_{ij}$ (a $3\times3$ complex matrix) and $\chi_{ij}$ (a complex number) via the Hubbard-Stratonovich transformation. The Lagrangian used in the paper has the form
$$
\begin{aligned}
\mathcal L={}&
\sum_i\psi_i^{n\dagger}i(\partial_t+ia_0(i))\psi_i^n
-\sum_{\langle ij\rangle}(\psi_i^{n\dagger}u_{ij}\psi_j^n+\text{h.c.})\\
&+\sum_i\lambda_i^{a\dagger}i(\partial_t+i\operatorname{Tr}a_0(i))\lambda_i^a
-\sum_{\langle ij\rangle}(\lambda_i^{a\dagger}\chi_{ij}\lambda_j^a+\text{h.c.})\\
&-\frac{N_f}{J_1}\sum_{\langle ij\rangle}\operatorname{Tr}(u_{ij}u_{ij}^\dagger)
-\frac{N_f}{J_2}\sum_{\langle ij\rangle}|\chi_{ij}|^2.
\end{aligned}
$$
Here we have suppressed the constant background charge term multiplying $\operatorname{Tr}a_0$ needed when using non-normal-ordered fermion numbers. The $a_0(i)$ is not introduced as a physical field initially, it is a Lagrange multiplier to impose the constraint on the physical states. For $J_3\ne0$, the Lagrangian also contain the coupling between the two link fields
$$
\delta\mathcal L=CN_f\sum_{\langle ij\rangle}\left(\chi_{ij}\det u_{ji}+\text{h.c.}\right).
$$
This reduces the two independent Abelian gauge transformations of the two hopping sectors to a common one. We can write the gauge transformations using a $U(3)$ matrix $G_i$ on each site:
$$
\begin{aligned}
\psi_i^n&\to G_i\psi_i^n,& \lambda_i^a&\to(\det G_i)\lambda_i^a,\\
u_{ij}&\to G_iu_{ij}G_j^\dagger,&
\chi_{ij}&\to(\det G_i)\chi_{ij}(\det G_j)^*.
\end{aligned}
$$
For $G_i=e^{i\phi_i/3}V_i$ with $V_i\in SU(3)$, the $\psi$ carries a color and U(1) charge $1/3$, while $\lambda$ is a color singlet carries U(1) charge 1. More precisely $U(3)=(U(1)\times SU(3))/\mathbb Z_3$, but locally its gauge fields are those of $U(1)$ and $SU(3)$.

It is important that up to now we have only rewritten a bosonic Hamiltonian in the form of a gauge theory. This does not guarantee that there are physical gauge bosons in the low energy theory, since the gauge field may have very strong fluctuations and be at confined phase. The emergence of gauge bosons is a property of the ground state instead of the representation we used to write our Hamiltonian.

What is special for the above model is that the $N_f$ gives us a parameter to control the gauge fluctuation. After integrating out the fermions we can get an effective action
$$
Z=\int\mathcal D a_0\,\mathcal D u\,\mathcal D\chi\,
e^{iN_f\int dt\,\widetilde{\mathcal L}_{\mathrm{eff}}(u,\chi,a_0)} .
$$
The effective Lagrangian $\widetilde{\mathcal L}_{\mathrm{eff}}$ does not explicitly depend on $N_f$, so in the large $N_f$ limit we can use the saddle point approximation and the fluctuations around the saddle point are small. The author assume the saddle point has $\pi$ flux on all plaquettes, just like the previous model
$$
\begin{aligned}
\bar\chi_{i,i+x}&=-i\chi,&\bar u_{i,i+x}&=-iu\mathbf 1_3,\\
\bar\chi_{i,i+y}&=-i(-1)^{i_x}\chi,&\bar u_{i,i+y}&=-i(-1)^{i_x}u\mathbf 1_3,\\
\bar\chi_{i,i+z}&=-i(-1)^{i_x+i_y}\chi,&\bar u_{i,i+z}&=-i(-1)^{i_x+i_y}u\mathbf 1_3,\\
\bar a_0(i)&=0.
\end{aligned}
$$
(The paper does not give a proof that this ansatz is always the ground state of the above Hamiltonian, it assumes the parameters or the Hamiltonian can be chosen to stabilize this ansatz.) The fermions in the mean field background is the same $\pi$ flux hopping model as before. Thus each one-component lattice fermion gives us two four-component Dirac fermions around $k=0$ and $k=Q_z$.

In total, there are $2N_f\times3\times2$ Dirac fermion components from $\psi$ (counting colors) and $N_f\times2$ from $\lambda$, which is $2N_f$ families with six quark components and one lepton in each family. Each quark has U(1) charge $1/3$ and each lepton has U(1) charge 1 in the charge convention of the author.

Now we introduce fluctuations of the link fields around the mean field solution. The phase fluctuations can be written as
$$
u_{ij}=\bar u_{ij}e^{ia_{ij}},\qquad
\chi_{ij}=\bar\chi_{ij}\det(e^{ia_{ij}})=\bar\chi_{ij}e^{i\operatorname{Tr}a_{ij}}
$$
with $a_{ij}$ a $3\times3$ Hermitian matrix (assuming the relative phase mode is locked by the coupling between the two hopping sectors). We have the decomposition
$$
a_\mu=\frac{1}{3}A_\mu\mathbf 1_3+B_\mu,\qquad
\operatorname{Tr}B_\mu=0,
$$
where $A_\mu$ is the photon gauge field and $B_\mu=B_\mu^AT^A$ the gluon gauge field.

In the continuum limit the low energy effective Lagrangian of fermions is
$$
\mathcal L_{\mathrm{fermion}}=
\bar\psi_{I,n}(i\gamma^0D_0+iv_f\gamma^jD_j)\psi_{I,n}
+\bar\lambda_{I,a}(i\gamma^0D'_0+iv'_f\gamma^jD'_j)\lambda_{I,a},
$$
where $I=1,2$ denotes the two nodes and
$$
D_\mu=\partial_\mu+iB_\mu+\frac{i}{3}A_\mu,\qquad
D'_\mu=\partial_\mu+iA_\mu.
$$
If we integrate out the gauge fields we go back to the underlying bosonic model. But instead we integrate out the high energy fermions, then the gauge field obtains a kinetic term with coefficient proportional to $N_f$. Schematically the total effective Lagrangian is given by
$$
\mathcal L_{\mathrm{eff}}=\mathcal L_{\mathrm{fermion}}+
\frac{1}{\alpha_S}\left[\operatorname{Tr}F_{0j}F_{0j}
-\frac{c_a^2}{2}\operatorname{Tr}F_{ij}F_{ij}\right]+\cdots ,
\qquad \alpha_S\sim\frac{1}{N_f}
$$
where the spatial indices are summed and the gauge kinetic term is written with a real-time electric minus magnetic sign (the two gauge factors can have different couplings more generally). In the large $N_f$ limit the gauge fluctuations are weak. The author claims that in this model the PSG of the $\pi$ flux ansatz similarly protects the masslessness of artificial quarks and leptons. Thus under the assumed saddle point we obtain QED and QCD with massless Dirac fermions from a local bosonic model.

# Conclusion

What I think is the important difference between this theory and the conventional gauge theory is that here the gauge fields and the fermionic particles are not the fundamental d.o.f, but are two types of low energy excitations of the same quantum state. The gauge field can be understood as the fluctuations of closed string-nets and the fermionic particles as the ends of open strings. Moreover, different quantum orders with the same symmetry may have different PSGs for the particle hopping and some of them guarantee the existence of massless excitations.

The masslessness protected by PSG is not the same with the exact masslessness in all interacting theories. The PSG forbids the fermionic mass terms induced by high energy fluctuations, but the low energy theory could have an IR strongly coupled scale. For example the one loop running of the $SU(3)$ coupling of our model is determined by the coefficient
$$
b_0=11-\frac23(2N_f),\qquad
\mu\frac{dg_s}{d\mu}=-\frac{b_0}{16\pi^2}g_s^3+\cdots.
$$
If $b_0>0$ ($N_f\leq8$ for the even integer $N_f$), the gauge coupling increases in the IR and could generate a dynamical scale
$$
\Lambda\sim M\exp\left(-\frac{8\pi^2}{b_0g_s^2(M)}\right)
$$
with $M$ the microscopic cutoff. This scale could be much smaller than the microscopic scale even without a very small bare fermion mass. Note that the one loop running itself does not prove that there is a mass gap or that the quarks acquire a mass; one also needs to know the IR phase of the theory. Also the controlled large $N_f$ limit in the previous section is not the same with this small $N_f$ regime.

Finally there are still some problems if we want to understand the real world from the string-net condensation. The fermions obtained in the above model are Dirac fermions, i.e. the left handed and right handed fermions carry the same gauge representation. They are not yet the chiral fermions of the Standard Model. What the author calls the emerging chiral symmetry is a symmetry protecting the masslessness of Dirac fermions, which is a different thing with obtaining a chiral gauge theory. We also do not naturally obtain Lorentz symmetry since the velocities of emergent fermions and gauge bosons can be different, and the author did not discuss the origin of gravity in such a local bosonic model.

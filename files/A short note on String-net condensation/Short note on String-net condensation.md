notes when reading 0404617

# 1 Introduction

For many years, it was thought that Landau’s theory of symmetry breaking could describe essentially all phases and phase transitions. It appeared that all continuous phase transitions were associated with a broken symmetry. 

However, the FQH is a exception, there are many phase which are different but with same symmetry. This has revealed a new type of order——topological order, and the theory is not fully understood.

What Landau theory gives
- low energy effective theories for general ordered phases: Ginzburg-Landau field theories
- lassification of symmetry-breaking states (230 different crystal phases in three dimensions)
- allow us to determine the universal properties of the quasiparticle excitations (e.g. whether they are gapped or gapless)
- a physical picture for the emergence of ordered phases: particle condensation

Also in topological order we can say
- The low energy behavior of topological phases are gapped and are described by tqft.
- topological order is characterized by robust ground state degeneracy, nontrivial particle statistics, and gapless edge excitations
- Fermions and anyons can emerge as collective excitations of purely bosonic models

In this paper, the author mainly discuss the "doubled" topological phases, which is described by a sym of two TQFT with opposite chiralities. It is unclear to what extent the results generalize to chiral topological phases such as in the FQH effect.

The microscopic Hamiltonian effectively describes the dynamics of string-nets, if the kinetic energy of the string-nets dominates the string-net tension, then the string-net condense: large string-nets with a typical size on the same order as the system size fill all of space. The result is a doubled topological phase.

The author also shows that each topological phase is associated with a tensor category, which is a 6 index object $F^{ijk}_{lmn}$ which satisfies certain algebraic equations. 

This also provides exactly soluble Hamiltonians and ground state wave functions for each of these phases. Those exactly soluble Hamiltonians describe local bosonic models (or spin models). They realize all discrete gauge theories (in any dimension) and all doubled Chern-Simons theories (in (2 + 1) dimensions). The authors also find that 3+1 D string-net condensation naturally gives rise to both emerging gauge bosons and emerging fermions. Thus, string-net condensation provides a mechanism for unifying gauge bosons and fermions in (3 + 1) and higher dimensions.

# 2 The String-net picture

## 2.1 String-nets and gauge theories

All deconfined gauge theories can be understood as string-net condensates where the strings are essentially electric flux lines. 

Begin with the $\mathbb{Z}_2$ lattice gauge theory
$$
H_{\mathbb{Z}_2} = -U\sum_i\sigma^x_i + t\sum_p \prod_{edges\ of\ p}\sigma^z_j
$$
The Hilbert space is formed by states satisfying ($I,i,p$ as sites, links and plaquettes)
$$
\prod_{legs\ of\ I}\sigma^x_i|\Phi\rangle = |\Phi\rangle
$$
we can regard the links with $\sigma^x=-1$ as string occupied. This means only closed string is allowed in the Hilbert space. The first term $-U\sum_i\sigma^x_i$ is then the string tension while the second term $t\sum_p \prod_{edges\ of\ p}\sigma^z_j$ is a string kinetic energy. The confining phase corresponds to a large electric energy and hence a large string tension $U>>t$, where GS is therefore the vacuum configuration with a few small strings. The deconfined phase corresponds to a large magnetic energy and hence a large kinetic energy. The ground state is thus a superposition of many large string configurations. The deconfined phase is a quantum liquid of large strings.

Similarly, we can formulate $U(1)$ gauge theory using electric flux lines, however here's more than one type of flux line, which is labeled by integers, also they have to be oriented to indicate the direction of the flux.

The flux lines even do not have to form a loop, only by ensuring Gauss law is obeyed is okay.
$$
E_1+E_2+E_3 = 0
$$

Moreover, we can even formulate $SU(2)$ string-net configurations. The edges are half integers $\{E_1,E_2,E_3\}$ and the branching rules are given by the triangle inequality
$$
E_i\le E_j+E_k\qquad E_1+E_2+E_3\in\mathbb{Z}
$$
Generally, the branching rule constrains that if three strings meet at a point, then the product of the representations $E_1\otimes E_2\otimes E_3$ must contain the trivial representation.

## 2.2 General picture

We will focus on trivalent networks where each node or branch point is attached to exactly 3 strings.  To specify a particular string-net model, one needs to provide the following data:

- String types: number of different string types , label them with integers $i=1,\cdots,N$
- Branching rules: set of all triplets of string types that are allowed to meet at apoint
- String orientations: The dual string type $i^*$ associated with each string type $i$, the duality is nilpotent
$$
(i^*)^*=i
$$
This data describes the detailed structure of the stringnets. The Hilbert space of the string-net model is then defined in the natural way. The states in the Hilbert space are simply linear superpositions of different spatial configurations of string-nets.

We then write the string net Hamiltonian
$$
H = UH_U + tH_t
$$
where is a sum of potential (string tension) and kinetic energy pieces, when $U>>t$, the string tension dominates and we expect the ground state to be the vacuum state with few small string-nets, when $t>>U$, the kinetic energy dominates and we expect the ground state to consist of many large fluctuating string-nets, we say this phase is condensed. There should be a phase transition at some $t/U$.

The author then show all doubled topological phases in $2+1$ dimensions can be described by string-net condensation.

# 3 String-net condensation in 2+1 dimensions

## 3.1 Fixed-point wave functions

The author constructs a special fixed-point wave function for each string-net condensed phase, which capture the universal properties of the corresponding phases.

Each such wave function is associated with a six index object $F^{ijk}_{lmn}$, the author then derive a one-to-one correspondence between doubled topological phases and tensor categories. Also Tureav has a classification of 2+1 D TQFT.

We expect that a string-net condensed state is as superposition of many different string-net configurations, each has a size typically on the same order as the system size. Implying the string-net condensed wave function has a non-trivial long distance structure.

Generally we expect the universal features of a string-net condensed phase are contained in the long distance character of the wave functions. We expect the two wave functions will look the same at long distance and only differ in short distance details.

So, In short, the goal is to know the wave function
$$
|\Phi\rangle = \sum_X\Phi(X)|X\rangle
$$
Suppose $\Phi$ is some fixed-point wave function, we believe it's the ground state of some fixed-point Hamiltonian
$$
H = tH_t = t\sum_iH_{t,i}
$$
where there's no string tension terms. The author also assume that the Hamiltonian is unfrustrated, where there's a common ground state where every kinetic term can has its lowest energy
$$
H_{t,i}|\Phi\rangle = E_i|\Phi\rangle
$$
every $H_{t,i}$ only changes the string's shape in a small area, so this makes a linear relation of two local configurations
$$
\Phi(X_1)=c_1\Phi(X_2)+c_2\Phi(X_3)
$$
The the author takes a heuristic approach, they first guess the form of local constrains, then let them being self-consistent.
- $\Phi(\text{locally curved string}) = \Phi(\text{locally straight string})$，the reason is that the RG fixed point wave function should be topological invariant.
- $\Phi(\text{configuration+type-i loop})=d_i\Phi(\text{configuration})$，here $d_i$ is a number which is called quantum dimension. In model of groups, $d_i$ is the dimension of group representation, but this is generally a complex number in string-net models. This is motivated by the scale invariance of wave function, since there/s no close string whenever the critical scale is larger then the string size, it should be proportional to the original wave function.
- $\Phi(\text{a local bubble with i,j index})=\delta_{ij}\Phi(\text{a local bubble with i,i index})$, this means only when the index are same then the bubble contributes. This has a similar motivation, when the scale is larger then close string the loop is ignored, but $\Phi(i-dot-j)=0$ so the rule is derived.
- \Phi(fusion i-j-m and m-l-k) =\sum_n F^{ijm}_{kln} \Phi(fusion i-l-n and n-j-k), this coefficient is generally a complex constant for 6 index. 

The author also introduce a new type of string as the 0 string or empty string, which means there's no string. We define $0^*=0$ and $\{i,j,0\}$ is allowed iff $i=j^*$.

However, not every choice of $(F^{ijm}_{kln},d_i)$ corresponds to a string-net condensed phase, a generic choice even lead to self-inconsistence, then only choice that give rise to self-consistent rules and a well-defined wave function are those satisfying
$$
F^{ijk}_{j^*i^*0}=\frac{v_k}{v_iv_j}\tilde{\delta}_{ijk}\\
F^{ijm}_{kln}=F^{lkm^*}_{jin}=F^{jim}_{lkn^*}=F^{imj}_{k^*nl}\frac{v_mv_n}{v_jv_l}\\
\sum_{n=0}^N F^{mlq}_{kp^*n}F^{jip}_{mns^*}F^{js^*n}_{lkr^*}=F^{jip}_{q^*kr^*}F^{riq^*}_{mls^*}
$$
where $v_i=v_{i^*}=\sqrt{d_i}$, also $d_0=v_0=1$. $\tilde{\delta}_{ijk}$ is $1$ while $\{i,j,k\}$ is allowed. Solution of these equation are tensor categories, they are 1-1 corresponded to $2+1$D string-net condensed phase (or equivalently doubled topological phases). 

It's highly non-trivial to find solutions of this equation, however each group $G$ provides a solution. Where $i$ is every irreducible representations of the group, $d_i$ are the dimensions of the representations, $F^{ijm}_{kln}$ is the $6j$ symbol of the group. In this type of solution, the low energy EFT is a deconfined gauge theory with gauge group $G$.

Another solution comes from $6j$ symbols of quantum groups, where the low energy EFT are doubled Chern-Simons gauge theories.

This picture gives a emergence of gauge theory, while unifying it with fermionic statistics.
### 6j symbol recall
We here shortly review the $6j$ symbol of classical groups, for quantum group since it's a big and unfamiliar topic to me, so I shall study it after and write some note .

For $SU(2)$ , we know the infamous Clebsch-Gordan coefficients
$$
|j,m\rangle = \sum_{m_1,m_2} C^{jm}_{j_1m_1,j_2m_2} |j_1,m_1\rangle\otimes|j_2,m_2\rangle
$$
the so called *Wigner 3j symbol* is just proportional to the CG coefficients
$$
\begin{pmatrix} j_1&j_2&j_3\\ m_1&m_2&m_3 \end{pmatrix} = \frac{(-1)^{j_1-j_2-m_3}}{\sqrt{2j_3+1}} C^{j_3,-m_3}_{j_1m_1,j_2m_2}
$$
But if we consider three angular momentum, we have 
$$
V_{j_1}\otimes V_{j_2}\otimes V_{j_3}
$$
where we have two ways to do the compose. The two ways gives two basis
$$
|((j_1j_2)j_{12},j_3)JM\rangle,\quad |(j_1,(j_2j_3)j_{23})JM\rangle
$$
the two basis can transform
$$
|((j_1j_2)j_{12},j_3)JM\rangle = \sum_{j_{23}}F^{j_1j_2j_3}_{J;j_{12}j_{23}}|(j_1,(j_2j_3)j_{23})JM\rangle
$$
and Wigner $6j$ symbol is 
$$
F^{j_1j_2j_3}_{J;j_{12}j_{23}} = (-1)^{j_1+j_2+j_3+J} \sqrt{(2j_{12}+1)(2j_{23}+1)} \begin{Bmatrix} j_1&j_2&j_{12}\\ j_3&J&j_{23} \end{Bmatrix}
$$
The Racah formula directly computes the Wigner 6j symbol, or we can also compute it by multiple CG coefficients.

We generally have 
$$
V_a\otimes V_b = \bigoplus_c N^c_{ab} V_c
$$
the matrix element of interwiner
$$
T^c_{ab}:V_c\to V_a\otimes V_b
$$
gives the general CG coefficients. We also can do the compose of three representations to give 6j symbol for general groups. 
$$
L_e: V_d \overset{T^d_{ec}}{\longrightarrow} V_e\otimes V_c \overset{T^e_{ab}\otimes \mathrm{id}}{\longrightarrow}V_a\otimes V_b\otimes V_c
$$
$$
R_f: V_d \overset{T^d_{af}}{\longrightarrow} V_a\otimes V_f \overset{\mathrm{id}\otimes T^f_{bc}}{\longrightarrow}V_a\otimes V_b\otimes V_c
$$
We have the generalized 6j symbol as
$$
L_f = \sum_f [F^{abc}_d]_{ef}R_f
$$
where
$$
[F^{abc}_d]_{ef} = \frac{1}{\dim V_d}\mathrm{Tr}_{V_d}(R_f^{\dagger}L_e)
$$

## 3.2 Fixed-point Hamiltonians

For every $(F^{ijm}_{kln},d_i)$ satisfying the self-consistency conditions and the unitarity condition
$$
F^{i^*j^*m^*}_{k^*l^*n^*} = (F^{ijm}_{kln})^*
$$
we can construct an exactly soluble Hamiltonian. The model is a spin system on a honeycomb, each spin can be in $N+1$ different states 
$$
0,1,\cdots,N
$$
and each link has an orientation. The Hamiltonian is given by
$$
H = -\sum_{I} Q_I -\sum_p B_p\qquad B_p=\sum_{s=0}^N a_s B_p^s
$$
the coefficients $a_s$ satisfies $a_{s^*}=a^*_s$. The first operator $Q_I$ act on different sites, for a vertex $(i,j,k)$
$$
Q_I(i,j,k) = \tilde{\delta}_{ijk}(i,j,k)
$$
where the $\tilde{\delta}_{i,j,k}$ is the branching rule operator, this is 1 when the branching is allowed and 0 when not allowed. We think the second therm $B_p$ as a magnetic flux operator, measuring the flux though the plaquette $p$. Each $B^s_p$ is an operator that acts on the 12 links that are adjacent to vertices of the hexagon $p$, which is a $(N+1)^{12}\times (N+1)^{12}$ matrix. However, the action of $B^s_p$ does not change the spin states on the 6 outer links, thus $B^s_p$ can be block diagonalized into $(N+1)^6$ blocks, each of $(N+1)^6\times (N+1)^6$ dimension
$$
B^{s,g'h'i'j'k'l'}_{p,ghijkl}(abcdef)
$$
has the action
$$
B_p^s|abcdef;ghijkl\rangle ={}\sum_{g',h',i',j',k',l'} B_{p,ghijkl}^{s,g'h'i'j'k'l'}(abcdef)|abcdef;g'h'i'j'k'l'\rangle
$$
We define
$$
B^{s,g'h'i'j'k'l'}_{p,ghijkl}(abcdef) := F^{al^*g}_{s^*g'l'^*} F^{bg^*h}_{s^*h'g'^*} F^{ch^*i}_{s^*i'h'^*}F^{di^*j}_{s^*j'i'^*} F^{ej^*k}_{s^*k'j'^*} F^{fk^*l}_{s^*l'k'^*}
$$
this is equivalent to insert a close loop string and do the fusion for each edge in the plaquette.

The Hamiltonian satisfies the following properties
- First , each $B^s_p$ and $Q_I$ all commute with each other so the Hamiltonian is exactly soluble
- Since $B_p = \sum_{s=0}^N a_s B^s_p$, the system can be in $N+1$ different quantum phases.
- The choice $a_s = \frac{d_s}{\sum_{i=0}^N d_i^2}$ is a phase with a smooth continuum limit, the ground state wave function for this parameter choice is topologicallly invariant.
We can understand the $Q_I$ and $B_p$ as electric and magnetic flux operators in the standard lattice gauge theory with gauge group $G$, in this paper author focus on the smooth topological phase choice.

## 3.3 Quasiparticle excitations

Close string are unobservable, and the action of an open string operator on the ground state depends only on its endpoints. Each topologically nontrivial quasiparticle is associated with a string operator that commutes with the Hamiltonian. This can be stated as 
$$
[W_{\alpha}(P),Q_I] = [W_{\alpha}(P),B_p] = 0
$$
when the vertex and plaquette have no interaction with the two ends for openstring. And close string are
$$
[W_{\alpha}(P),H]=0
$$

We consider the simple string operator $W(P)$, which creates a type-s string along the path of the string $P$. $B^s_p$ is the simplest example of type-s simple string operator $W(\partial p)$,  from $B^s_p$, we have the ansatz
$$
W_{i_1\cdots i_L}^{i'_1\cdots i'_L} (e_1\cdots e_L) = \left(\prod_{k=1}^{L}F_k^s\right) \left(\prod_{k=1}^{L}\omega_k\right)
$$
where $e_1,\cdots,e_N$ are the spin states on edges, for $F^s_k$, it is 
$$
F^{e_ki^*_ki_{k-1}}_{s^*i'_{k-1}i^{'*}_k}
$$
if $I_k$ turns left, and
$$
F^{e_ki^*_{k-1}i_k}_{si'_ki^{'*}_{k-1}}
$$
if turns right. Also
$$
\omega_k = \frac{v_{i_k}v_s}{v_{i'_k}}\omega^{i'_k}_{i_k}
$$
if $I_k,I_{k+1}$ turns right,left, and
$$
\omega_k = \frac{v_{i_k}v_s}{v_{i'_k}}\bar{\omega}^{i'_k}_{i_k}
$$
turns left right. Otherwise $\omega_k=1$. Here $\omega^i_j,\bar{\omega}^i_j$ are two two index objects that characterize the string $W$. Remember that $v_i:=\sqrt{d_i}$ here.

The major difference between this generalized string operator and $B^s_p$ is the occur of the additional $\prod^N_{k=1}\omega_k$, which is a phase factor depends on the spin states. We can have the operator $W(P)$ commute with $H$ if $\omega^i_j,\bar{\omega}^i_j$ satisfy
$$
\bar{\omega}^m_j F^{sl^*i}_{kjm^*}\omega^l_i\frac{v_jv_s}{v_m} = \sum_{n=0}^N F^{ji^*k}_{s^*nl^*}\omega^n_kF^{jl^*n}_{ksm^*}
$$
$$
\bar{\omega}^j_i = \sum_{k=0}^N\omega^k_{i^*}F^{is^*k}_{i^*sj^*}
$$
In another perspective, the solution to these equations give all the type of the string operators, we know that $|\omega^j_i\frac{v_iv_s}{v_j}|$, for $(2+1)D$ Abelian gauge theory we have three types of solution, corresponding to electric particles, magnetic particles and particles with both charges.

We now generalize the simple string operators, it's natural that we need to generalize them, for example we multiply two simple string operator, the result is not generally a simple string operator
$$
W_{s_1}(P)W_{s_2}(P)|0\rangle = \sum_{s}\delta_{ss_1s_2}|s\rangle
$$
the general string operator allows the string type to change
$$
W_{i_1\cdots i_L}^{i'_1\cdots i'_L} (e_1,\ldots,e_L)=\sum_{\{s_k\}} \left(\prod_{k=1}^{L}F_k^{s_k}\right) \operatorname{Tr} \left(\prod_{k=1}^{L}\Omega_k^{s_k}\right)
$$
where the first term is the inserting of string operator, and the second term is the changing of internal string channel. The author gives a similar definition as $\omega_k$, for a string turns right and then left
$$
\Omega^{s_k}_k = \frac{v_{i_k}v_{s_k}}{v_{i'_k}}\Omega^{i'_k}_{s_ks_{k+1}i_k}
$$
and for left and then right is
$$
\Omega^{s_k}_k = \frac{v_{i_k}v_{s_k}}{v_{i'_k}}\bar{\Omega}^{i'_k}_{s_ks_{k+1}i_k}
$$
for other cases
$$
\Omega^{s_k}_k = \delta_{s_ks_{k+1}}\mathrm{id}
$$

In the upper definition, $\Omega^i_{stj}$ and $\bar{\Omega}^i_{stj}$ are two 4 index objects that characterize the string operator $W$. For any quadruple of string types $i,j,s,t$, these are matrices of dimension $n_s\times n_t$, for the simple $s_0$ case then $n_s=\delta_{s_0s}$. In these case, these matrix are complex number which are simply the simple $\omega$
$$
\Omega^i_{stj} = \omega^i_j\delta_{ss_0}\delta_{ts_0}\qquad \bar{\Omega}^i_{stj} = \bar{\omega}^i_j\delta_{ss_0}\delta_{ts_0}
$$
we need to further constrain the $\Omega$'s to ensure they commute with the Hamiltonian
$$
\begin{aligned}
\sum_{s=0}^N \bar{\Omega}^m_{rsj}F^{sl^*i}_{kjm^*}\Omega^l_{sti}\frac{v_jv_s}{v_m} &= \sum_{n=0}^N F^{ji^*k}_{t^*nl^*}\Omega^n_{rtk}F^{jl^*n}_{krm^*}\\
\bar{\Omega}^j_{sti}&=\sum_{k=0}^N\Omega^k_{sti^*}F^{it^*k}_{i^*sj^*}
\end{aligned}
$$
the solution $(\Omega_m,\bar{\Omega}_m)$ to these equations give all the different closed string operators $W_m$, we should note state not all solutions distinct, some solution can compose to others, we only need to consider the irreducible solutions which cannot be composed by any others. To analyze a topological phase, one only needs to find the irreducible solutions $(\Omega_{\alpha},\bar{\Omega}_{\alpha})$, each solution corresponds to an irreducible representation of an algebraic object. In the case of lattice gauge theory, there is one solution for every irreducible representation of the quantum double $D(G)$ of the gauge group $G$. Similarly, in the case of doubled Chern-Simons theories there is one solution for each irreducible representation of a doubled quantum group. The number of such solutions is always finite.

After determined all the string operators $W_{\alpha}$, we can get their fusion rules
$$
W_{\alpha}W_{\beta} = \sum_{\gamma=1}^M h^{\gamma}_{\alpha\beta}W_{\gamma}
$$
Another thing we need to compute is the spin-statistics $s_{\alpha} : e^{i\theta_{\alpha}} = e^{2\pi is_{\alpha}}$, we can compute this by comparting the quantum mechanical amplitude for the following two process:
- we create a pair of quasiparticles $\alpha,\bar{\alpha}$ (from the ground state), exchange them, and then annihilate the pair
- we create and then annihilate the pair without any exchange
the ratio of the amplitudes is precisely $e^{i\theta_{\alpha}}$.

For $(\Omega_{\alpha},\bar{\Omega}_{\alpha},n_{\alpha})$ be the irreducible solution for $W_{\alpha}$, the two amplitudes are
$$
\begin{aligned}
&\mathcal{A}_1 = \sum_s d_s^2\mathrm{Tr}(\Omega^0_{\alpha,sss^*})\\
&\mathcal{A}_2 = \sum_{s}n_{\alpha,s}d_s
\end{aligned}
$$
and 
$$
e^{i\theta_{\alpha}} = \frac{\mathcal{A}_1}{\mathcal{A}_2}
$$
moreover, we consider the mutual statistics of two particles $\alpha$ and $\beta$, we can consider the following process: create  two pairs of quasiparticles $\alpha,\bar{\alpha},\beta,\bar{\beta}$, braid $\alpha$ around $\beta$ then annihilate the two pairs, the element $s_{\alpha,\beta}$ is defined to be the quantum mechanical amplitude of this process divided by $D$ where $D^2 = \sum_{\alpha}d_{\alpha}^2 = \sum_{\alpha}(\sum_s n_{\alpha,s}d_s)^2$ , the explicit expression is
$$
s_{\alpha\beta} = \frac{\mathcal{A}}{D} = \frac{1}{D}\sum_{ijk}\mathrm{Tr}(\Omega^k_{\alpha,iij^*})\mathrm{Tr}(\Omega^{k^*}_{\beta,jji^*})d_id_j
$$
# 4 String-net condensation in 3+1 and higher dimensions

In this section, the author generalize the result to 3+1 and even higher dimensions, there's a 1-1 correspondence between 3+1 and higher string-net condensations and symmetric tensor categories. The low energy effective theories for these states are gauge theories coupled to bosonic or fermionic charges.

In 2+1 D, the lattice need not to be a honeycomb lattice, it can rather choose from generic trivalent lattice in 2D. We can also construct trivalent lattice for 3D, the simplest example is by splitting the vertex of cubic lattice. However, it turns out that this model cannot be exactly solved, because the magnetic flux operator $B^s_p$ do not commute in general.

Why not commute? This originate from the difference of plaquettes, in honeycomb, the neighboring plaquette always share precisely two vertices, but in higher dimensions they may share three or more vertices. This brings a obvious question, if we assign an orientation for each trivalent vertices, there are some plaquette that the boundary does no only turn left or turn left, this means we cannot regard the boundaries of the 3D plaquettes as small closed strings the way we did in two dimensions. But the magnetic flux operators $B^s_p$ only commute if their boundaries are small closed strings.

To resolve this problem, we need to define a Hamiltonian using the general simple string operators $W(\partial p)$ rather then the small closed strings $B^s_p$. Suppose we choose $(\omega^i_{sj},\bar{\omega}^i_{sj})$ that string operators satisfy $W_rW_s = \sum_t\delta_{rst}W_t$ to ensure that $W_s(\partial p)$ are anologous to $B^s_p$, the higher dimensional generalization of the Hamiltonian is
$$
H = -\sum_I Q_I - \sum_pW_p\qquad W_p=\sum_{s=0}^N W_s(\partial p)
$$
since the close curves in higher dimensional do not intersect an even number of times in general, we should let
$$
\omega^i_{jk} = \bar{\omega}^i_{kj}
$$
to be satiefied. One can show that if this additional constraint is satisfied, then the higher dimensional Hamiltonian (31) is exactly soluble, and he ground state wave function is defined by local topological rules analogous to 2D.

The author conjecture that there is a one-to-one correspondence between topological stringnet condensed phases in 3+1 or higher dimensions and the solution $(F^{ijm}_{kln},\omega^i_{jk},\bar{\omega}^i_{jk})$ . The solution correspond to a special class of tensor categories - symmetric tensor categories. Thus, just as tensor categories are the mathematical objects underlying string condensation in (2 + 1) dimensions, symmetric tensor categories are fundamental to string condensation in higher dimensions.

Unlike in two dimensions, higher dimensional quasiparticles necessarily have trivial mutual statistics, and must be either bosonic or fermionic.

However, gauge theories do satisfy the symmetry condition and therefore do correspond to higher dimensional string-net condensates. The gauge theory solution is obtained by letting the string-type index run over the irreducible representations of the gauge group, quantum dimension as the representation dimension, and $F^{ijm}_{kln}$ as the $6j$ symbol of the group. We can let
$$
\omega^i_{jk}\frac{v_jv_k}{v_i} = -1
$$
for $j=k$ and
$$
\omega^i_{jk}\frac{v_jv_k}{v_i} = 1
$$
for $j\ne k$, this gives a solution for symmetric tensor category.

Another type of higher dimensional solution is the twisted gauge theory solution, they are obtained by twisting the usual gauge theory solution
$$
\tilde{\omega}^i_{jk} = \omega^{i}_{jk}(-1)^{P(j)P(k)}
$$
where $P(i)$ is some assignment of parity to each representation. The assignment must be selfconsistent in the sense that the tensor product of two representations with the same (different) parity, decomposes into purely even (odd) representations. If all the representations are assigned an even parity - that is $P(i)$ is trivial - then the twisted gauge theory reduces to standard gauge theory.

The major physical distinction between twisted gauge theories and standard gauge theories is the quasiparticle spectrum. All particles are bosonic in standard gauge theory, but we have fermionic particles in twisted gauge theories. This feature suggests that gauge interactions and Fermi statistics may be intimately connected. The string-net picture may be the bridge between these two seemingly unrelated phenomena.

Moreover, mathematical work on symmetric tensor categories suggests that the only solutions is ordinary gauge solution and twisted gauge theory.

Moreover, it is also to define Membrane condensation for higher dimensional string-net theories.




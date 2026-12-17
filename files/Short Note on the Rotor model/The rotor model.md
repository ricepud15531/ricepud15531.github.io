# 0 The rotor dynamics
Consider the Schrodinger equation
$$
-\frac{\hbar^2}{2m}\frac{\partial^2}{\partial \theta^2}\psi(\theta) = E\psi(\theta)\qquad \theta\in[0,2\pi)
$$
together with the periodic condition
$$
\psi(\theta+2\pi) = \psi(\theta)
$$
the solution is
$$
\psi(\theta) = C_1\sin(\kappa\theta+\theta_0)\qquad \kappa=\sqrt{2mE/\hbar}
$$
the quantization is $\kappa\in\mathbb{Z}$. This means the eigenvalue of 
$$
L^z:=-i\hbar\frac{\partial}{\partial\theta}
$$
is an integer. Also we have the lifting and lowering operator
$$
L^{\pm} = e^{\pm i\theta}
$$
the complete basis is labeled by the eigenvalue of $L^z$ for many rotors
$$
|\{m_i\}\rangle = \bigotimes_i|m_i\rangle
$$


# 1 Emergent photons with bosonic charges

The model is a quantum rotor model with rotors on the links of a cubic lattice, each rotor is a particle in a circle, the position is $\theta$ while the angular momentum is $L^z = I\dot{\theta}$, the Hamiltonian is given by
$$
H = V\sum_{\bf{I}} Q_{\bf{I}}^2 +J\sum_i(L_i^z)^2-g\sum_p(B_p+h.c)
$$
where
$$
B_p = L_1^+L_2^-L_3^+L_4^-\qquad Q_{\bf{I}} = (-1)^{\bf{I}}\sum_{legs\ of\ {\bf{I}}} L^z_{i}
$$
and ${\bf{I}}=(I_x,I_y,I_z)$，$(-1)^{\bf{I}} :=(-1)^{I_x+I_y+I_z}$ also $L^{\pm}=e^{\pm i\theta}$ are the raising and lowering operators of $L^z$.

The rotor model exhibits string-net condensation in the regime $V\gg g\gg J>0$, the condensed ground state is a quantum liquid of string nets which has two types of excitations, the string collective motion correspond to photons and string endpoints correspond to charges.

- $Q_{\bf I}$ commute to the Hamiltonian, so we can label the eigenstates by eigenvalue $\{q_{\bf I}\}$, for $V\gg J,g$, the low energy physics is completely contained in the charge-0 sector.
- The $L^z=0$ is vacuum while the $L^z=\pm 1$ makes a string, the charge-0 sector is given by many of such closed string. In the charge-0 sector, the $J$ term of string tension and $g$ term of string kinetics exists and there are two regimes.
- When $J\gg g$, then the ground is void. When $g\gg J$, the ground is string net condensed. We expect a phase transition between these two states at some $J/g\sim O(1)$.
- The low energy excitation in the condensed phase are string net states, and the high energy excitations are open strings, which has non zero charges.

We now recall the gauge theory, the interaction is characterized by the fine structure constant $\alpha$. The author shows that $\alpha$ has the order of $\sqrt{J/g}$ and the speed of light $c$ is of order $\sqrt{gJa^2}$ where $a$ is the lattice constant. This result provides insight into the phase transition between the normal and string-net condensed states: the normal state corresponds to the large $\alpha$ confining phase of the gauge theory, while the stringnet condensed state corresponds to the small $\alpha$ deconfined phase. The string-net condensation transition is the usual confinement-deconfinement transition from gauge theory.

Consider the Hamiltonian for a $U(1)$ gauge theory coupled to a charge 1 Higgs field $e^{i\phi}$ on a lattice
$$
H = V\sum_{\bf I}n_{\bf I}^2+J\sum_{\langle {\bf IJ}\rangle} E^2_{\bf IJ} - 2g\sum_{\langle \bf IJKL \rangle }\cos(A_{\bf IJ}+A_{\bf JK}+A_{\bf KL}+A_{\bf LI})\\ -2t\sum_{\langle \bf IJ \rangle}\cos(\phi_{\bf I}-\phi_{\bf J}-A_{\bf IJ})
$$
where $\langle {\bf IJ} \rangle$ and $\langle {\bf IJKL} \rangle$ are for links and plaquettes. The operator $E_{\bf IJ}$ is the integer valued electric field which has
$$
[A_{\bf IJ},E_{\bf IJ}]=i
$$
also $n_{\bf I}$ is the occupation number has
$$
[\phi_{\bf I},n_{\bf I}]=i
$$
The Gauss' law holds for this Hamiltonian
$$
\sum_{\langle \bf IJ \rangle} E_{\bf IJ} = n_{\bf J}
$$
the lattice gauge theory model has a complete basis
$$
E_{\bf IJ}|\{e_{\bf IJ},n_{\bf I}\}\rangle = e_{\bf IJ}|\{e_{\bf IJ},n_{\bf I}\}\rangle\\
n_{\bf I}|\{e_{\bf IJ},n_{\bf I}\}\rangle = n_{\bf I}|\{e_{\bf IJ},n_{\bf I}\}\rangle
$$
similarly the rotor model has the complete basis $|\{l^i_z\}\rangle$ , we can map the states by
$$
e_{\bf IJ} = (-1)^{\bf I}l^z_i\\
n_{\bf I} = (-1)^{\bf I}\sum_{legs\ of\ \bf I}l^z_i
$$
this corresponds the operator $n_{\bf I}$ and $E_{\bf IJ}$ to $Q_{\bf I}$ and $(-1)^{\bf I}L^z_{\bf I}$. Also maps $\cos(A_{\bf IJ}+A_{\bf JK}+A_{\bf KL}+A_{\bf LI})$ onto $\frac{1}{2}(B_p+h.c)$ and $\cos(\phi_{\bf I}-\phi_{\bf J}-A_{\bf IJ})$ onto $\cos(\theta_i)$. We conclude that the $t=0$ lattice gauge theory can be mapped onto the rotor model.


The author then modify the rotor Hamiltonian so that the point defects have dynamics, adding the $H_{hop}$ term which does not commute with $Q_{\bf I}$
$$
H_{hop} = -2t\sum_i\cos(\theta_i)=-t\sum_i(L_i^++L_i^-)
$$
this term makes the charges hop from site to site just as in a nearest neighbor tight binding model, if we examine the mapping, we see that this corresponds to $\cos(\Delta_k\phi(r)-A_k(r))$, the full Hamiltonian is equivalent to $U(1)$ field coupled to charge with finite mass.

The authors then show the statistics of the charges in $J=0$ limit, where $B_p$ commutes with the Hamiltonian, we can divide the space to different sectors $\{\theta_p\}$ where each flux has $B_p = e^{i\theta_p}$. Since the algebra has $[L_i^{\pm},L_j^{\pm}]=0$, we have the hopping algebra
$$
L_i^+L_j^iL_k^+ = L_k^+L_j^-L_i^+
$$
which is Bosonic statistics.

# 2 Emergent photons with fermionic charges

In this section the author introduce another rotor model by a twist, this twisted rotor model gives rise to emergent photons and fermionic charges.

We first define the general string operator
$$
W(C) = L_{i_1}^+L_{i_2}^-L_{i_3}^+\cdots L_{i_n}^-
$$
we can see that $B_p$ is a special case for the general string operator. When $C=i_1\cdots i_n$ is a closed curve, then $W(C)$ commutes with all charge operators and all other close string operators
$$
[Q_I,W(C)]=[W(C'),W(C'')]=0
$$
in this way, the general string operator can be viewed as the Wilson loop operators measuring the flux through a curve $C$. It turns out that there is another string operator which we call the “twisted string operator” - that also  has this property. Defined by
$$
\tilde{W}(C) = (L^+_{i_1}L_{i_2}^-\cdots)(-1)^{\sum_{legs\ of\ C}n_i^CL_i^z}
$$
where $n_i^C$ is the number of times that the link $i$ crosses the curve $C'$ where $C'$ is some framing of $C$. (which is a curve drawn next to $C$, but not exactly on it)

We now define the twisted rotor model, 
$$
H^{twisted}_{rotor} = V\sum_{\bf I}Q_{\bf I}^2 + J\sum_i(L_i^z)^2 - \sum_p g (\tilde{B}_p+h.c)\\
Q_{\bf I}=(-1)^{\bf I}\sum_{legs\ of\ \bf I}L_i^z\\
\tilde{B}_p = L_1^+L_2^{-}L_3^+L_4^-(-1)^{L_1^z+L_4^z+L_5^z+L_6^z+L_7^z+L_8^z+L_9^z+L_10^z}
$$

This is actually equivalent to the untwisted rotor model, since the two set of operators $(Q_{\bf I},\tilde{B}_p,L_i^z)$ and $(Q_{\bf I},B_p,L_i^z)$ satisfy the same commutation relation.

We can similarly add the hopping term for the twisted theory, the untwisted hopping term is $-t(W(i)+W(i)^{\dagger})$, by analogy the twisted hopping term is choose to be $-t(\tilde{W}(i)+\tilde{W}(i)^{\dagger})$, the result is
$$
H^{twisted}_{hop} = -t\sum_i(\tilde{L}^+_i+\tilde{L}^-_i)
$$
where the phase term is $(-1)^{L_5^z+L_6^z},(-1)^{L_7^z+L_8^z},(-1)^{L_3^z+L_4^z}$ for i is x,y,z direction. We should note that the low energy physics of $H_{rotor}^{twisted}+H_{top}^{twisted}$ described a $U(1)$ gauge field coupled to charges with finite mass. However, these charges are not Higgs bosons as in the untwisted case. So the two full Hamiltonians are not equivalent.

Similarly, we find that the hopping operator satisfy the fermionic hopping algebra
$$
\tilde{L}_i^+\tilde{L}_j^-\tilde{L}_k^{+} = -\tilde{L}_k\tilde{L}_j^{-}\tilde{L}_i^+
$$
One might expect that, by analogy with the untwisted case, there is a mapping to fermionic lattice gauge theory. However, no such mapping exists. The reason is that, at the lattice scale, these fermions behave differently from the usual fermions in a tight binding model.

- In fermionic tight binding model of spinless fermions, one site can be occupied by 0 or 1 fermion, however in this model one site can be occupied by arbitrary fermions.
- in a standard tight binding model, the fermions are totally noninteracting in the zero coupling limit $J=0$, but the fermions do interact now.

These difference are not important when $V\gg 1$, but when $V$ is not large then it matters. In order to make our calculation well-controlled, we need to modify the twisted rotor model so that the fermions are equivalent to tight binding model fermions, even at the lattice scale.

# 3 Engineering massless Dirac fermions

In this section, the author modify the twisted rotor model so that the fermions are exactly equivalent to tight binding model fermions.

There are many ways to do this, one method is divide the vertices into 3 classes, eee if $(I_x,I_y,I_z)$ are all even, ooo if all odd and others are mixed. Then the $V$ term is modified to 
$$
V\left(\sum_{eee}Q_{\bf I}(Q_{\bf I}-1)+\sum_{ooo}Q_{\bf I}(Q_{\bf I}+1)+\sum_{mixed}Q_{\bf I}^2\right)
$$
when taking the $V\to \infty$ limit, $eee\in\{1,0\}$ and $ooo\in\{0,-1\}$ and $mixed=0$ . Then they modify the hopping Hamiltonian to
$$
-t\sum_{\langle i j\rangle, collinear}(\tilde{L}^+_i\tilde{L}^-_j+\tilde{L}^-_i\tilde{L}^+_j)
$$
the rotor model Hamiltonian is
$$
H = J\sum_i(L^z_i)^2-g\sum_p(\tilde{B}_p+h.c)-2\mu\sum_iL^z_i+\\ +V\left(\sum_{eee}Q_{\bf I}(Q_{\bf I}-1)+\sum_{ooo}Q_{\bf I}(Q_{\bf I}+1)+\sum_{mixed}Q_{\bf I}^2\right)\\ -t\sum_{\langle i j\rangle, collinear}(\tilde{L}^+_i\tilde{L}^-_j+\tilde{L}^-_i\tilde{L}^+_j)
$$
we now solve this Hamiltonian. Since $Q_{\bf I}$ and $\tilde{B}_p$ commute, we choose the basis
$$
|\{q_{\bf I},\theta_p\}\rangle
$$
where $Q_{\bf I}|\{q_{\bf I},\theta_p\}\rangle = q_{\bf I}|\{q_{\bf I},\theta_p\}\rangle$ and $\tilde{B}_p|\{q_{\bf I},\theta_p\}\rangle = e^{i\theta_p}|\{q_{\bf I},\theta_p\}\rangle$ , let $t=J=0$,  the energy is
$$
E={}V\left[ \sum_{\mathrm{eee}}q_I(q_I-1) +\sum_{\mathrm{ooo}}q_I(q_I+1) +\sum_{\mathrm{mixed}}q_I^2 \right]\\ -\mu\sum_I(-1)^Iq_I -2g\sum_p\cos\theta_p
$$
the particle number is 
$$
N = \sum_{eee}q_{\bf I}-\sum_{ooo}q_{\bf I}
$$
the energy is for $V\to \infty$
$$
E = -\mu N -2g\sum_p\cos\theta_p
$$
Now we turn on the hopping term, the hopping operator for eee is 
$$
\tilde{t}_{I,I+2\nu} = -tP\tilde{L}_i^+\tilde{L}_j^-P
$$
and for ooo is
$$
\widetilde t_{I,I+2\nu} = -tP\widetilde L_i^-\widetilde L_j^+P
$$
the Hamiltonian is
$$
H_{\mathrm{t.b.,eff}} ={}\sum_{\mathrm{eee},\nu} (\widetilde t_{I,I+2\nu}+\mathrm{h.c.})+\sum_{\mathrm{ooo},\nu} (\widetilde t_{I,I+2\nu}+\mathrm{h.c.})\\-\mu N-2g\sum_p\cos\theta_p
$$
since $\widetilde t_{IL}\widetilde t_{KI}\widetilde t_{IJ} = -\widetilde t_{IJ}\widetilde t_{KI}\widetilde t_{IL}$ ，the particle remains fermionic statistics. We can calculate that
$$
\widetilde t_{IJ} \widetilde t_{JK} \widetilde t_{KL} \widetilde t_{LI}=(-t)^4 e^{i\sum_{p\in\langle IJKL\rangle}\theta_p} n_I(1-n_J)(1-n_K)(1-n_L)
$$
where gives the same phase that the 4 internal plaquettes determines.


For this model, we can also use fermionic operator to realize it, for
$$
\{c_I,c_J\}=0,\qquad \{c_I,c_J^\dagger\}=\delta_{IJ}
$$
and 
$$
\widetilde t_{I,I+2\nu} = -t\,e^{\pm i( A_{I,I+\nu}+A_{I+\nu,I+2\nu} )} c_I^\dagger c_{I+2\nu}
$$
we have the Hamiltonian
$$
H_{\mathrm{t.b.,eff}} ={}-t\sum_{\mathrm{eee},\nu} \left( e^{i\mathcal A_{I,I+2\nu}} c_I^\dagger c_{I+2\nu} +\mathrm{h.c.} \right)\\-t\sum_{\mathrm{ooo},\nu} \left( e^{-i\mathcal A_{I,I+2\nu}} c_I^\dagger c_{I+2\nu} +\mathrm{h.c.} \right)\\-\mu\sum_{\mathrm{eee}}c_I^\dagger c_I -\mu\sum_{\mathrm{ooo}}c_I^\dagger c_I-2g\sum_p\cos\theta_p
$$


The Hamiltonian $H_{t.b,eff}$ naturally gives rise to Fermi liquid behavior. For $g\gg |J|,|t|$, the minimum corresponds to $\theta_p = 0$, in this configuration, choosing $A_{IJ}=0$, the Hamiltonian is 
$$
H_f=-t\sum_{I,\nu} (c_I^\dagger c_{I+2\nu}+\mathrm{h.c.}) -\mu\sum_Ic_I^\dagger c_I
$$
for each sublattice with 2a lattice constant. Do Fourier transformation
$$
c_I=\frac1{\sqrt{N_s}} \sum_{\mathbf k}e^{i\mathbf k\cdot\mathbf r_I} c_{\mathbf k}
$$
we obtain
$$
H_f=\sum_{\mathbf k} E(\mathbf k)c_{\mathbf k}^\dagger c_{\mathbf k}\\
E(\mathbf k) =-2t\left[ \cos(2k_xa)+\cos(2k_ya)+\cos(2k_za) \right]-\mu
$$
for $\mu\in(-6t,6t)$, there's Fermi surface with $E({\bf k})=0$ , but the fermion here is still not the relativistic Dirac fermion the author wants.

To get a massless Dirac fermion, we introduce a $\pi$-flux tight-binding model, which is defined by changing the hooping amplitude
$$
t\to t\chi_{IJ},\qquad \chi\in\{1,-1\}
$$
the author define
$$
\chi_{{\bf I},{\bf I}+2{\bf x}} = 1\quad \chi_{{\bf I},{\bf I}+2{\bf y}} = (-1)^{I_x/2}\quad \chi_{{\bf I},{\bf I}+2{\bf z}} = (-1)^{(I_x+I_y)/2}
$$
for eee sublattice and
$$
\chi_{{\bf I},{\bf I}+2{\bf x}} = 1\quad \chi_{{\bf I},{\bf I}+2{\bf y}} = (-1)^{(I_x-1))/2}\quad \chi_{{\bf I},{\bf I}+2{\bf z}} = (-1)^{(I_x+I_y-2)/2}
$$
for ooo sublattice

In this way, each fermion sees an effective flux of $\sum_{p\in\langle {\bf IJKL}\rangle}\theta_p+\pi$ through each $\langle {\bf IJKL}\rangle$.

The hopping amplitude now change as $n_x,n_y$ is odd or even, so the unit cell need to be enlarge to 4 vertices. The Hamiltonian after Fourier transformation is no longer a number but a $4\times 4$ matrix now
$$
H=\sum_{\mathbf k} \Psi_{\mathbf k}^\dagger h(\mathbf k) \Psi_{\mathbf k}
$$
where
$$
h(\mathbf k)=-2t\big[ \cos(2k_xa)\Gamma_x+\cos(2k_ya)\Gamma_y+\cos(2k_za)\Gamma_z \big]-\mu\mathbb 1_4
$$
where $\Gamma_x = \sigma_x\otimes 1,\ \Gamma_y=\sigma_z\otimes\sigma_x,\ \Gamma_z=\sigma_z\otimes\sigma_z$. The length or the energy is
$$
E_\pm(\mathbf k) =\pm2t\sqrt{ \cos^2(2k_xa)+ \cos^2(2k_ya)+ \cos^2(2k_za) }-\mu
$$
The Brillouin zone is
$$
k_x\in\left[-\frac{\pi}{4a},\frac{\pi}{4a}\right),\\ k_y\in\left[-\frac{\pi}{4a},\frac{\pi}{4a}\right),\\ k_z\in\left[-\frac{\pi}{2a},\frac{\pi}{2a}\right)
$$
and there're two independent nodal points
$$
\mathbf K_\pm= \left( \frac{\pi}{4a}, \frac{\pi}{4a}, \pm\frac{\pi}{4a} \right)
$$
we can expand the dispersion relation near the nodal points
$$
{\bf k}={\bf K}_\pm +{\bf q}
$$
we can obtain
$$
E_{\pm}({\bf q})\simeq\pm v_f|{\bf q}|
$$
which is the dispersion relation of nonrelativistic fermion.

More over, there are two nodal points and there's a 2 degeneracy of energy bond, we have 4 Dirac fermions in total
$$
\mathcal L_{\mathrm{eff}} = -\frac14F_{\mu\nu}F^{\mu\nu} + \sum_{q=\pm1}\sum_{f=1}^{2} \bar\psi_{q,f} i\gamma^\mu D_\mu^{(q)} \psi_{q,f}
$$
where we assume the propagating speed of photon and fermions are the same, but this is not the general case, where
$$
c_{\gamma}\sim a\sqrt{gJ}\quad c_f\sim at
$$
to realize Lorentz invariance, we need to equalize these two variables.

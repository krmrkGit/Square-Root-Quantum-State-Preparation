# Square-Root-Quantum-State-Preparation
This project implements a quantum circuit preparing a quantum state according to the square root function. This is a simplified version of the algorithm from the paper ["Quantum state preparation via piecewise QSVT"](https://quantum-journal.org/papers/q-2025-07-03-1786/pdf/). 

# Overview
The goal of this project is to implement a simplified version of the piecewise QSVT state preparation algorithm in
https://quantum-journal.org/papers/q-2025-07-03-1786/pdf/.

The rough idea of this paper is that given a reasonable function 
$f(x)$ and $n$ qubits in states $|00...0\rangle$, efficiently we construct a quantum circuit so that after applying the circuit, the coefficient of $|x\rangle$ becomes approximately $f(x)$ for each $x=0,1,..,2^n-1$ (up to the normalization of the coefficients so that the norm is 1, as well as the linear transformation of the input variable $x$). The paper achieves this by splitting the domain of the function $f(x)$ into segments and then approximating it by polynomials (piecewise). The technique the paper uses to construct a quantum circuit realizing these polynomials piecewise is called "piecewise QSVT."

As an example, the paper disucsses the function $\sqrt{x}$ (or more generally $x^{\alpha}$ with 
$\alpha\in (0,1)$
) on the domain $[0,1]$.
Due to the normalization and the scaling, the goal is to load the state
$$\frac{1}{\sqrt{\mathcal{N}}} \sum_{x=0}^{2^n-1}\sqrt{\frac{x}{2^n}} |x\rangle,$$
where 
$\mathcal{N}=\sum_{x=0}^{2^n-1}{\frac{x}{2^n}}.$

 In this case, the interval  is split up into segments of form 
 $[2^{-i}, 2^{-i+1}]$
 for integers $i=1,..,n$ and the last segment $[0,2^{-n}]$. The polynomials in these pieces are approximated using Chebyshev approximations.   

In this project, we implement the state preparation of the function $\sqrt{x}$ using the same technique, but only for a single segment like $[\frac{1}{4}, \frac{1}{2}]$.
Due to this simplification, we use QSVT instead of piecewise QSVT, but we follow the same general strategy.

# the main function 'state_prep_sqrt_parity_split()'

In short, our main function 'state_prep_sqrt_parity_split()' achieves the following. The inputs are the following items.

*   $[a,b]$ is an interval with $0<a<b<1$ on which we approximate the function $\sqrt{x}$
*   $n$ is the number of qubits
*   $d$ is the degree of the Chebyshev approximation.   

The program returns a quantum circuit (and an additional sub-circuit) which sends the state $|n \textit{ copies of }0⟩\otimes |00...0⟩$ (the second half is the ancilla qubits) to a state which is **_approximately_** equal to
$$\frac{1}{\mathcal{N}}\sum_{x=0}^{2^n-1}p_{a,b}(1-2\cdot \frac{x}{2^n})|x⟩\otimes |00...0\rangle$$
Here,
$$p_{a,b}(x)= \sqrt{\frac{a-b}{2}x+\frac{a+b}{2}}$$
for $x\in [-1,1]$, which is a transformation of the function $\sqrt{x}$ on the domain $[a,b]$, so that the domain is now redefined to be $[-1,1]$ and the input variable is reflected. For instance, in the summation above, $x=0$ would yield the coefficient $p_{a,b}(1)=\sqrt{a}$, and $x=2^n-1$ would yield a coefficient that's close to $p_{a,b}(-1)=\sqrt{b}$. Also, $\mathcal{N}$ is a normalization factor so that the norm of the coefficients is 1.

The output state is only 
**_approximately_**
equal to the summation for two reasons. Firstly, there is a small probability that we get a garbage state which we minimize by amplitude amplification. Secondly, our construction is inherently an approximation of the square root function via the degree $d$ Chebyshev approximation on the given interval.

# General idea of the main function

The rough idea of the algorithm is the following.

1.   Linear block encoding. This produces a block encoding so that the coefficient of $|x\rangle\otimes |00...0\rangle$ is $1-2\cdot \frac{x}{2^n}$ for each $x$, up to simultaneous scaling.
1.   Pre-computing the degree $d$ Chebyshev polynomial approximation on the interval.
1. QSVT step. This has the effect of transforming the linear block encoding from before to a polynomial block encoding. Here, we use the polynomial from step 2. This has two complications: (a) the polynomial can be of mixed parity (i.e. contains odd and even degree terms) (b) the imaginary part of QSVT can contain garbage.
1. Amplitude Amplification. By nature of block encoding, the final result will be the mixture of the desired states and garbage states. They can be distinguished by whether appropriate flag qubits are zero or not. We amplify the coefficients of the expected states using GroverOperator.

# Example with visualizations
Consider 
$[a,b]=[\frac{1}{4},\frac{1}{2}]$, $n=d=3$.

* (Step 1) In this case, the linear block encoding step yields the following (on the target bases):
![linear block](linear_block.png)

We are implementing the linear function whose output values span roughly between -1 and 1 for the input values $x=0,1,2,..,7$ (because $n=3$), so we obtain this graph. 

* (Interlude) As a simple example of a QSVT which transforms $x\in [-1,1]$ to $f(x)=2x^2-1$, we obtain the following: 
![quadratic](quadratic_example_state_prep.png)

This polynomial is simpler than the actual degree 3 Chebyshev approximation since it is an even polynomial. 

* (Steps 2 & 3)
We use the degree 3 Chevyshev approximation of the square root function on the domain $[\frac{1}{4},\frac{1}{2}]$ (whose input is appropriately rescaled to fit the interval $[-1,1]$). This is more technical since it is of mixed parity. Notice that the observed data points are much smaller than the values on the target graph of the normalized square root function. However, up to a scaling, they are close to each other. This is caused by the presence of garbage states for the bases whose ancilla qubits are nonzero.
![state prep no AA](state_prep_no_AA.png)

* (Step 4)
By applying amplitude amplification, we minimize the garbage states. As a result, the values of the target function are close to the observed data points. 
![state prep_full](state_prep_full.png)

In the sequel, we will explain some key components of the circuit.  
# Registers used
1. x_register (n qubits) This is the main register. We aim to prepare its states. 
1. k_register (n qubits) This is the helper regiter for linear block encoding.
1. carry_register (n qubits) This is used for "compute carry" logic in linear block encoding.
1. flag_register (1 qubit) This is also used in linear block encoding for phase flip.
1. lcu_register (1 qubit) This is used for adding up the even/odd degree QSVT's.
1. real_register (1 qubit) This is used for isolating the real part of the QSVT.

# Linear block encoding 
The goal here is to produce a linearly decreasing sequence of coefficients from 1 to -1 over the $2^n$ possible states. The key trick here is to use a helper register "k_register" of the same size. Roughly speaking, we prepare the helper register in the uniform state using the Hadamard gate, and then we count for how many of these distinct states of k_register, the sum of the indices of k_register and the x_register will be at least $2^n$. The number of such states of k_register linearly increases as the function of the index of the x_register. Thus, we can use this trick to produce linearly decreasing coefficeints. 
The following circuit structure is from the original paper. 
![fig1](fig1.png)
In my implementation, the function 'carry()' checks whether adding up the indices of x_reister and k_register will overflow n-qubits.

# Chebyshev approximation 
This is fairly standard and can be implemented by numpy library. My function get_approx_sqrt() completes this task.

# QSVT
This part is somewhat technical, and my implementation diverges from the one of the paper. In the paper, they consider a multiplexed variant of a mixed parity QSVT (see Figure 5 of the paper) which is needed in the presence of multiple segments to consider simultaneously. Even in our single segment setup, we still need to deal with QSVT applied to a polynomial of mixed parity. To deal with this mixedness, we use the LCU technique where we consider the odd degree part and the even degree part of the polynomial separately and combine them by using a superposition via the LCU qubit. The angles needed for each QSVT are computed using 'poly_to_angles()' method of pennylane, but in order to deal with the previous constructed block encoding, we build the QSVT sequence manually. This is handled in 'build_parity_qc()' with the help of 'ancilla_rotation_gate()' function.

Another complication here is that the QSVT implemented this way is only correct on the real part (see [pennylane](https://docs.pennylane.ai/en/stable/code/api/pennylane.qsvt.html)). For this reason, we isolate the real part by using real_register. In my code, 'real_isolation_qc' is the circuit achieving this. The construciton of this circuit boils down to the fact that the real part of a unitary matrix can be obtained by summing the matrix with its inverse (up to scaling).  

# Amplitude amplification 
This part appears fairly standard, and this is impemented in 'amplification()' function via GroverOperator library. This part has the effect of amplifying the states whose ancilla qubits are in the 0 states.


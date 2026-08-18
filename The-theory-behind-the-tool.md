Formal verification provides techniques and tools allowing us to guarantee a safe, correct and reliable behaviour of systems.
One of the major challenges faced in the field is _uncertainty_.
In modern systems, software, hardware and physical components are deeply intertwined, often connected through complex networks and interacting with other heterogeneous systems or even with humans. 
For instance, in cyber-physical systems (CPS) and medical devices the software component has to interact with a highly changing, unpredictable environment and make safety-critical decisions.
Consider the controller of an autonomous vehicle that needs to decide whether to accelerate, brake or steer based on the current positioning of the other vehicles on the road as perceived through its sensors.
There are several factors that can affect sensor readings, such as, instrument precision, environmental conditions, hardware failures, or cyber-physical attacks.
To trust the decision made by the controller, we need guarantees on the fact that measurement noise will not severely affect the decision-making procedure, and that the controller is ready to react to unexpected changes of behaviour in the surrounding vehicles.

For the verification and analysis of systems operating under uncertainty, classic model checking techniques have been extended and enhanced to evaluate robustness, resilience and fault-tolerance of systems.
Specifically, robustness is a measure of the capability of the system to tolerate perturbations, namely to maintain its intended behaviour even in their presence.
We have introduced STARK, in this setting, to model and analyse the behaviour of dynamical systems interacting with an unpredictable environment.
STARK differs from well-known tools for (statistical) model checking and formal verification, like HyTECH, mCRL2, PRISM, Storm, UPPAAL, etc., for its purely data-driven model of behaviour and the possibility to include uncertainty in the specification and verification of requirements on behaviour.

The core of STARK is constituted by the [_evolution sequence model_](https://doi.org/10.46298/lmcs-19%283:2%292023) for the representation of systems behaviour, and two temporal logics for the specification and verification of requirements: [_Robustness Temporal Logic_](https://arxiv.org/abs/2212.11158) (_RobTL_) and _Distribution Temporal Logic_ (_DisTL_).

In the bibliographical references reported at the end of this page, we have argued that, using the evolution sequence model, the study of robustness boils down to being able to measure both, the effect of **perturbations** on the behaviour of a given system, and the capability of a (perturbed) system to fulfil its original tasks.
To this end, we make use of a **distance over distributions on data states**, measuring their differences with respect to a given target, and then we exploit the operators of RobTL to analyse the evolution of this distance on the evolution sequences, while possibly taking into consideration _different objectives and perturbations in time_.




# The evolution sequence model

The basic idea behind the evolution sequence model is to model the _agents_ and the _environment_ as separate entities, and then model their interaction in terms of the changes that they induce on a shared _data space_ **D**, containing the values assumed by the _parameters_ and _variables_ necessary to represent the considered system.
We call **system configuration** the triple consisting of the set of internal states of the agents, the set of functions constituting the environment, and the current state of the data space, called **data state** and represented by a mapping **d** from variables to values.

At each step, the agents and the environment induce some changes on the data state providing thus a new data state at the next step.
Those modifications are also subject to the presence of uncertainties, meaning that it is not always possible to determine exactly the values assumed by data at the next step.
Hence, we model the changes induced at each step as a probability measure on the attainable data states.

The behaviour of the system is then entirely expressed by its **evolution sequence**, i.e., the sequence of probability measures over the data states obtained at each step.
In other words, the evolution sequence is the discrete-time version of the cylinder of _all possible trajectories_ of the system.


## Modelling the data space

We define the data space by means of a _finite_ set $\mathrm{Var}$ of variables representing environmental conditions, values perceived by sensors, and the state of actuators.
Without loosing generality, we can assume that each variable $x$ takes values over some domain $D_x$ that is either a finite set, or a compact subset of $\mathbb{R}$.
Moreover, as the set of variables is finite, we can always assume it to be ordered.

Elements in a data space are then $n$-ples of the form $(v_1,\dots,v_n)$, with $v_i \in D_{x_i}$, which can be also identified by means of functions $\mathbf{d} \colon \mathrm{Var} \to \mathbb{R}$ from variables to values, with $\mathbf{d}(x) \in D_x$ for all $x \in \mathrm{Var}$. 
Each function $\mathbf{d}$ identifies a particular configuration of the data in the data space, and it is thus called a **data state**.


## Modelling the agents

We introduce a simple process calculus allowing us to specify the behaviour of agents that interact with a data state in a given environment.

$$P ::= (\overline{e} \text{ <- } \overline{x}).P_1 \text{ } | \text{ } \text{ if } [e] P_1 \text{ else } P_2 \text{ } | \text{ } \sum_{i \in I} r_i \cdot P_i \text{ } | \text{ } P_1 ||_r P_2 \text{ } | \text{ } P_1 || P_2 \text{ } | \text{ } A$$

$$e ::= v \in \mathbb{R} \text{ } | \text{ } x \in \mathrm{Var} \text{ } | \text{ } op_{k}(e_1,\ldots,e_k)$$

where $P,P_i$ range over processes, $e,e_i$ range over expressions, $r,r_i,\ldots$ range over probability weights in $[0,1]$, $I$ is finite, $A$ ranges over process variables, and $op_k$ indicates a measurable operator $\mathbb{R}^{k}\rightarrow \mathbb{R}$.
We assume that for each process variable $A$ we have a single definition $A \stackrel{\mathit{def}}{=} P$. 
Moreover, we require that $\sum_{i \in I} r_i =1$, and that $\mathrm{var}(P_1) \cap \mathrm{var}(P_2) = \emptyset$ for any process $P_1 || P_2$, where $\mathrm{var}(P)$ is the set of variables occurring in $P$.
Finally, $\overline{e}$ denotes a sequence of expressions, and $\overline{x}$ a sequence of variables.

* In a single action a process can read and update a set of state variables. This is done via _prefix_ $(\overline{e} \text{ <- } \overline{x}).P$ that first evaluates the sequence of expressions $\overline{e}$ in the current data state, and then assigns the results to sequence of variables $x$, which are stored in the data state and evolve according to the environment before being available at next step, when the process will behave as $P$.
We use $\surd$ to denote the empty prefix, i.e., the prefix in which the sequences $\overline{e}$ and $\overline{x}$ are empty, meaning that, in the current time step, the process does not read or update variables.

* Process $\text{if } [e] P_1 \text{ else } P_2$ behaves either as $P_1$, if $e$ evaluates to $1$, or as $P_2$, if $e$ evaluates to $0$.

* Then, $\sum_{i\in I}r_i \cdot P_i$ is the _generative probabilistic choice_: it has probability $r_i$ to behave as $P_i$.

* The _generative probabilistic interleaving_ construct $P_1 ||_r P_2$ lets the two argument processes to interleave their actions, where at each step the first process moves with probability $r$ and the second with probability $(1-r)$.

* We also provide a _synchronous parallel composition_ construct $P_1 || P_2$ that lets the two arguments perform their actions in a synchronous fashion, provided $P_1$ and $P_2$ do not modify the same variables.

* Finally, process variable $A$ allows us to specify recursive behaviours by equations of the form $A \stackrel{\text{def}}{=} P$.
To avoid Zeno behaviours we assume that all occurrences of process variables appear guarded by prefixing constructs in $P$. 

### Effects on the data state

Actions performed by a process can be abstracted in terms of the **effects** they have on the data state, i.e., via _substitutions_ of the form $\theta = [x_{i_1}\leftarrow v_{i_1},\ldots, x_{i_k}\leftarrow v_{i_k}]$, also denoted by $\overline{x}\leftarrow \overline{v}$ for $\overline{x}=x_{i_1},\ldots,x_{i_k}$ and $\overline{v}=v_{i_1},\ldots,v_{i_k}$. 
Since process operations on data and expressions are assumed to be measurable, we can model the effects as measurable functions $\theta \colon D \to D$ such that $\theta(\mathbf{d}) = \mathbf{d}[\overline{x}=\overline{v}]$ whenever $\theta = \overline{x} \leftarrow \overline{v}$.
We denote by $\Theta$ the set of effects.
The behaviour of a process can then be defined by means of a function $\mathsf{pstep}$ that given a process $P$ and a data state $\mathbf{d}$ yields a discrete distribution over the pairs effect-process.


## Modelling the environment

To model the action of the environment on data we use a mapping $\mathcal{E}$ taking a data state to a distribution over data states.

Due to the interaction with the program, in our model the probability induced by $\mathcal{E}$ at the next time step **depends only** on the current state of the data space.
It is then natural to assume that the behaviour of the environment is modelled as a discrete time Markov process, and to define function $\mathcal{E}$ we only need the initial distribution on data states.

Since the environment is an ensemble of physical phenomena, it is represented by a system of equations of the form $x' = f(x)$, for $x \in \mathrm{Var}$, and thus with the obvious syntax.
Hence, for simplicity, we do not explicitly present a syntactic definition of the environment, but we model it directly as a function over data states.  



## Evolution sequences

We call _configuration_ the triple $(P,\mathbf{d},\mathcal{E})$ consisting of the current state of the agents $P$, the current data state $\mathbf{d}$ and the environment $\mathcal{E}$.

As the agents-environment interplay can be observed only in the changes they induce on the data states, we define the *evolution sequence* of a configuration as the sequence of distributions over data states that are reached by it, step-by-step. 




# Distances over evolution sequences

In most application contexts, we have that both, the tasks of the system and possible perturbations over its behaviour, can be expressed in a purely data-driven fashion.
In the case of tasks, at any time step, any difference between the desired value of some parameters of interest and the data actually obtained can be interpreted as a flaw in the behaviour of the system.
We capture these flaws by means of **penalty functions**.
These penalties are then used to define a **ground hemidistance on data states**, expressing how much a data state is worse than another with respect to the task identified by the penalty. 
We then use **distance expressions** to extend this ground distance to distributions and evolution sequences. 


## Penalty functions

To capture how well a system is fulfilling a particular task, we use a **penalty function** $\rho \colon \mathbf{D} \to [0,1]$, i.e., a continuous function that assigns to each data state $\mathbf{d}$ a penalty in $[0,1]$ expressing how far the values of the parameters of interest (i.e., related to the considered task) in $\mathbf{d}$ are from their desired ones.
Hence, $\rho(\mathbf{d}) = 0$ if $\mathbf{d}$ respects all the parameters. 

We can then use a penalty function $\rho$ to obtain a **distance on data states**, i.e., the following $1$-bounded _hemimetric_:

$$m_{\rho,\tau}(d_1,d_2) = \max (\rho_{\tau}(d_2) - \rho_{\tau}(d_1), 0)$$

$m_{\rho,\tau}(\mathbf{d}_1,\mathbf{d}_2)$ expresses how much $\mathbf{d}_2$ is _worse_ than $\mathbf{d}_1$ according to the parameters that are of of interest at time $\tau$.


## Distance over distributions

We now need to lift the hemimetric $m_{\rho,\tau}$ to a hemimetric over distributions over data states.
To this end, we use the Wasserstein lifting:

$$W(m_{\rho,\tau})(\mu,\nu) = \inf_{c \in C(\mu,\nu)} \int_{D \times D} m_{\rho,\tau}(d,d') \partial c(d,d')$$

where $C(\mu,\nu)$ is the set of the _couplings_ of $\mu$ and $\nu$, namely the set of distributions $c$ over the product space having $\mu$ and $\nu$ as left and right marginal, respectively, namely $c(\mathbb{D} \times \mathbf{D}) = \mu(\mathbb{D})$ and $c(\mathbf{D} \times \mathbb{D}) = \nu(\mathbb{D})$.



## Distance expressions

Now that we have a way to measure the distance between two distributions over data states, we can define distances between evolution sequences.
To this end, we introduce a simple language for the specification of distance expressions:

$$\mathtt{exp} ::= \text{ } <^{\rho} \text{ } | \text{ } >^{\rho} \text{ } | \text{ } F^{I} \mathtt{exp} \text{ } | \text{ } G^{I} \mathtt{exp} \text{ } | \text{ } \mathtt{exp} U^{I} \mathtt{exp} \text{ } | \text{ } \min (\mathtt{exp}, \mathtt{exp}) \text{ } | \text{ } \max (\mathtt{exp}, \mathtt{exp}) \text{ } | \text{ } \sum_{k \in K} r_k \cdot \mathtt{exp}_k \text{ } | \text{ } \sigma(\mathtt{exp},\bowtie \zeta)$$

We use expressions $\mathtt{exp}$ to define distances between two evolution sequences, $S_1,S_2$, starting from a given time step, $\tau$:

* _Atomic expressions_ $<^{\rho}$ and $>^{\rho}$ are used to evaluate the distance between two distributions, at a given time step, with respect to the penalty function $\rho$.
Specifically: 
$$<^{\rho}(S_1,S_2,\tau) = W(m_{\rho,\tau})(S_{1}^{\tau},S_{2}^{\tau})$$ 
$$>^{\rho}(S_1,S_2,\tau) = W(m_{\rho,\tau})(S_{2}^{\tau},S_{1}^{\tau})$$ 
where $S_x^\tau$ denotes the distribution reached at time $\tau$ in the evolution sequence $S_x$.
We remark that since the ground distance $m_{\rho,\tau}$ is a hemimetric, in general the results of the computation of the two atomic expressions will be different (as hemimetrics are pseudometrics that are not necessarily symmetric).

* Then we provide three _temporal expression_ operators, namely $F^{I}$, $G^{I}$ and $U^{I}$, allowing for the evaluation of minimal and maximal distances over a given time interval.
Specifically:

$$F^{I}\text{ } \mathtt{exp} (S_1,S_2,\tau) = \min_{t \in I + \tau} \mathtt{exp}(S_1,S_2,t);$$

$$G^{I}\text{ } \mathtt{exp} (S_1,S_2,\tau) = \max_{t \in I + \tau} \mathtt{\exp}(S_1,S_2,t);$$

$$\mathtt{exp}1 \text{ } U^{I} \text{ } \mathtt{exp}2 (S_1,S_2,\tau) = \min_{t \in I + \tau} \max ( \mathtt{exp}2(S_1,S_2,t), \max_{t' \in I+\tau, t'< t} \mathtt{exp}1(S_1,S_2,t') ).$$


* The $\mathtt{min},\mathtt{max}$ and _convex combination_ $\sum_{K} w_k$ operators allow us to evaluate the corresponding mathematical functions over expressions.

* Finally, the _comparison operator_ $\sigma(\mathtt{exp},\bowtie \zeta)$ returns a value in $\{0,1\}$ used to establish whether the evaluation of $\mathtt{exp}$ is in relation $\bowtie$ with the threshold $\zeta$.
Specifically: 

$$
\sigma(\mathtt{exp},\bowtie \zeta)(S_1,S_2,\tau) = 
\begin{cases}
0 & \text{ if } \mathtt{\exp}(S_1,S_2,\tau) \bowtie \zeta, \\
1 & \text{ otherwise.}
\end{cases}
$$ 

Summarising, by means of expressions we can measure the differences between evolution sequences with respect to various tasks (penalty functions) and temporal constraints (temporal operators in the expressions).



# Perturbations

We use a **perturbation** to represent the effects of unpredictable, unreliable, or even malicious (like cyber-physical attacks) events on the current state of the system.
Hence, we model it as a function that maps a data state into a distribution over data states.
To account for possibly repeated, or different effects in time of a single perturbation, we make their definition also time-dependent.
Informally, we can think of a perturbation function as a list of mappings in which the $i$-th element describes the effects at time $i$.

To model perturbations, we offer the following simple language:

$$
\mathtt{p} ::= \text{ } \mathtt{nil} \text{ } | \text{ } \mathtt{f}@\tau \text{ } | \text{ } \mathtt{p}_1 ; \mathtt{p}_2 \text{ } | \text{ }
\mathtt{p}^n
$$

where:
* $\mathtt{nil}$ is the perturbation with _no effects_;

* $\mathtt{f}@\tau$ is an _atomic perturbation_, i.e., a function $\mathtt{f}$ that maps a data state to a distribution over data states, and that is applied precisely after $\tau$ time steps from the current instant;

* $\mathtt{p}_1 ; \mathtt{p}_2$ is a _sequential perturbation_, i.e., perturbation $\mathtt{p}_2$ is applied at the time step subsequent to the (final) application of $\mathtt{p}_1$;

* $\mathtt{p}^n$ is an _iterated perturbation_, i.e., perturbation $\mathtt{p}$ is applied for a total of $n$ times.

Given the specification of a perturbation, its effects on the current data state are obtained by means of two functions: $\mathsf{effect}(\mathtt{p})$, that describes the effect of $\mathtt{p}$ at the current step, and $\mathsf{next}(\mathtt{p})$, that identifies the perturbation that will be applied at the next step.
Both functions are defined inductively on the structure of perturbations.

$$
\mathsf{effect}(\mathtt{nil}) = \mathtt{id}
$$

$$
\mathsf{effect}(\mathtt{f}@\tau) = 
\begin{cases}
\mathtt{id} & \text{ if } \tau>0, \\
\mathtt{f} & \text{ if } \tau=0
\end{cases}
$$

$$
\mathsf{effect}(\mathtt{p}^n) = \mathsf{effect}(\mathtt{p})
$$

$$
\mathsf{effect}(\mathtt{p}_1; \mathtt{p}_2) = \mathsf{effect}(\mathtt{p}_1)
$$

$$
\mathsf{next}(\mathtt{nil}) = \mathtt{nil}
$$

$$
\mathsf{next}(\mathtt{f}@\tau) = 
\begin{cases}
\mathtt{f}@(\tau-1) & \text{ if } \tau>0, \\
\mathtt{nil}  & \text{ otherwise}
\end{cases}
$$

$$
\mathsf{next}(\mathtt{p}^n) =
\begin{cases}
\mathsf{next}(\mathtt{p});\mathtt{p}^{n-1} & \text{ if } n>0,\\
\mathtt{nil}  & \text{ otherwise}
\end{cases}
$$

$$
\mathsf{next}(\mathtt{p}_1; \mathtt{p}_2) = 
\begin{cases}
\mathsf{next}(\mathtt{p}_1); \mathtt{p}_2 & \text{ if } \mathsf{next}(\mathtt{p}_1) \neq \mathtt{nil}, \\
\mathtt{p}_2 & \text{ otherwise.}
\end{cases}
$$



# Robustness Temporal Logic

We have introduced RobTL as the first logic allowing one to express _temporal properties of distances_ over systems behaviours.
This is made possible by using atomic propositions of the form $\Delta(\mathtt{exp},\mathtt{p}) \bowtie \eta$ to evaluate the distance between an evolution sequence and its perturbed version at a given time step, where the distance is specified by an expression $\mathtt{exp}$ and the perturbation is specified by a perturbation function $\mathtt{p}$, and to compare it with the threshold $\eta$.
Then, we combine atomic propositions with classic Boolean and temporal operators, in order to extend these evaluations to the entire evolution sequence.

Hence, there are three main components constituting RobTL formulae: 
* the language to specify _distance expressions_;
* the language to specify _perturbations_;
* classic Boolean and temporal operators to specify requirements on the _evolution of distances in time_.

$$
\varphi :: = \text{ } \top \text{ } | \text{ } \Delta(\mathtt{exp},\mathtt{p}) \bowtie \eta \text{ } | \text{ } \neg \varphi \text{ } | \text{ } \varphi_1 \wedge \varphi_2 \text{ } | \text{ } \varphi_1 U^{I} \varphi_2
$$

Let $S$ be an evolution sequence, and $\tau$ a time step.
The satisfaction relation $\models$ is defined inductively on the structure of formulae as:

* $S,\tau \models \top$ for all $S,\tau$;

* $S,\tau \models \Delta(\mathtt{exp},\mathtt{p}) \bowtie \eta$ if and only if $\mathtt{exp}(S,S_{|_{\mathtt{p},\tau}},\tau) \bowtie \eta$ 
  * where $S_{|_{\mathtt{p},\tau}}$ is the evolution sequence that we obtain by applying the perturbation $\mathtt{p}$ to $S$ at time $\tau$;

* $S,\tau \models \neg \varphi$ if and only if $S,\tau \not\models \varphi$;

* $S,\tau \models \varphi_1 \wedge \varphi_2$ if and only if $S,\tau \models \varphi_1$ and $S,\tau \models \varphi_2$;

* $S,\tau \models \varphi_1 U^{I} \varphi_2$ if and only if there is a $\tau' \in I+\tau$ such that 
  * $S,\tau' \models \varphi_2$ and 
  * for all $\tau'' \in I+\tau, \tau''<\tau'$ it holds that $S,\tau'' \models \varphi_1$, where, for $I = [a,b]$, we let $I + \tau = \[a+\tau, b+\tau\]$.

### A note on temporal operators and time steps

We remark that:

* The temporal operators in the logic determine, together with the time step at which we evaluate the formula, the time step at which the perturbation is applied to the given evolution sequence, as well as the time step at which we start the evaluation of the distance.

* The temporal operators in the distance expressions allow us to evaluate, and compare, the distance between the evolution sequence at different time steps, but they never affect the time step at which perturbations are applied.



# Bibliographical references

If you want to discover more about the theoretical foundations of STARK, the following papers might be of interest to you:

* [RobTL: Robustness Temporal Logic for CPS](https://doi.org/10.4230/LIPIcs.CONCUR.2024.15), Valentina Castiglioni, Michele Loreti, and Simone Tini, Proceedings of CONCUR 2024, LIPIcs vol. 311, pages 15:1-15:23, [https://doi.org/10.4230/LIPIcs.CONCUR.2024.15](https://doi.org/10.4230/LIPIcs.CONCUR.2024.15), 2024.

* [STARK: A Software Tool for the Analysis of Robustness in the unKnown environment](https://drive.google.com/file/d/1mW1gIQLxNe-er-BmkEnB_7GxSiRXv-Y5/view?usp=share_link), Valentina Castiglioni, Michele Loreti and Simone Tini, Proceedings of COORDINATION 2023, Lecture Notes in Computer Science vol. 13908, pages 115-132, [https://doi.org/10.1007/978-3-031-35361-1_6](https://doi.org/10.1007/978-3-031-35361-1_6), 2023

* [A framework to measure the robustness of programs in the unpredictable environment](https://arxiv.org/abs/2111.15319), Valentina Castiglioni, Michele Loreti and Simone Tini. Logical Methods in Computer Science, vol. 19(3), [https://doi.org/10.46298/lmcs-19(3:2)2023](https://doi.org/10.46298/lmcs-19%283:2%292023), 2023.


* [DisTL: A Temporal Logic for the Analysis of the Expected Behaviour of Cyber-Physical Systems](https://ceur-ws.org/Vol-3587/4168.pdf), Valentina Castiglioni, Michele Loreti and Simone Tini. Proceedings of ICTCS 2023, CEUR Workshop Proceedings vol. 3587, pages 15-30, [https://ceur-ws.org/Vol-3587/4168.pdf](https://ceur-ws.org/Vol-3587/4168.pdf), 2023

* [How Adaptive and Reliable is your Program?](https://drive.google.com/file/d/1Lt45b-Oz2NjBbDlF55v3jpVUoKMTnMDQ/view?usp=sharing), Valentina Castiglioni, Michele Loreti and Simone Tini, Proceedings of FORTE 2021, Lecture Notes in Computer Science vol. 12719, pages 60-79, [https://doi.org/10.1007/978-3-030-78089-0_4](https://doi.org/10.1007/978-3-030-78089-0_4), 2021
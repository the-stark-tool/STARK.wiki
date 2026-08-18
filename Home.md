# STARK

We present the _Software Tool for the Analysis of Robustness in the unKnown environment_ (**STARK**), our Java tool for the specification, analysis and verification of dynamic, autonomous systems operating under uncertainty.
The tool offers the _evolution sequence model_ for the representation of systems' behaviour, and two temporal logics, namely _Robustness Temporal Logic_ (RobTL) and _Distribution Temporal Logic_ (DisTL), for the specification of requirements on such behaviour.

In the evolution sequence model, the behaviour of the system is modelled in terms of the modifications that the interaction of a set of agents (the cyber component) with an environment (the physical component) induces on a set of application-relevant data, called _data state_ (a set of variables and parameters with their current values).
Due to the unpredictability of the environment and potential approximations in the specification of agents, those modifications are modelled as an evolution sequence, i.e., a sequence of continuous distributions on the data states that are attainable at each step.

We introduced RobTL to specify properties of _robustness against perturbations_ of the agents in the system. 
Robustness is usually formalised as a _measure_ of the capability of agents to tolerate perturbations in the environmental conditions and still fulfil their tasks.
Hence, in RobTL robustness properties are defined by specifying temporal requirements on the evaluations of distances between the nominal behaviour of a system and its _perturbed_ version.
We use the term _perturbation_, instead of uncertainty, to stress that we are referring to probabilistic modifications on data that are unpredictable, uncontrollable.
RobTL is equipped with a Boolean semantics telling us whether robustness, expressed by some specified distance, against some specified perturbation is guaranteed.

There might be situations in which we do not have access to a full specification of the system, or it is not possible to know exactly which data are affected by a perturbation or when they are affected.
In these cases, we can use DisTL to specify sequences of distributions over data states that represent either some desired, expected, behaviour, or some unwanted, hazardous, behaviour.
The logic is then equipped with a real-valued semantics that allows us to establish to which extent a given evolution sequence satisfies such requirements.

Briefly, STARK includes:
* a domain specific specification language for systems, perturbations, distances, and RobTL formulae;
* a module for the simulation of the behaviour of systems and their perturbed versions;
* a module for the evaluation of distances between behaviours;
* a statistical model checker for RobTL formulae;
* a module for the interaction with the user (front-end).

## Contents of the STARK wiki

In this wiki we will explore these five modules in detail, giving to the users all the information they need to use STARK for their analysis.

1. [Getting started with STARK](https://github.com/quasylab/jspear/wiki/Getting-started-with-STARK)
2. [The theory behind the tool](https://github.com/quasylab/jspear/wiki/The-theory-behind-the-tool)
3. [The STARK Specification Language](https://github.com/quasylab/jspear/wiki/The-STARK-specification-language)
4. [The Java classes](https://github.com/quasylab/jspear/wiki/The-Java-classes)
5. [The command line interpreter](https://github.com/quasylab/jspear/wiki/The-command-line-interpreter)
6. [Case studies](https://github.com/quasylab/jspear/wiki/Case-studies)

Moreover, a short demo can be found [here](http://quasylab.unicam.it/stark/).

## The STARK team

[Valentina Castiglioni](https://sites.google.com/view/valentinacastiglioni/home), [Michele Loreti](https://micheleloreti.com/), [Simone Tini](https://sites.google.com/view/simone-tini)

If you want to know more about STARK, have some questions, or run into a bug, please contact us at thestarktool@gmail.com

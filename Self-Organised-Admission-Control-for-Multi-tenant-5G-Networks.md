In this chapter, a few AI techniques will be proposed in order to develop a self-organised AC for multi-tenant 5G networks. More specifically, the main objective is focused in self-learning the optimal value of the term ∆C(s,n), which was previously defined. The proposed methods correspond to the well known AI discipline of ML, in which two main learning algorithms arise:

* Supervised learning: primarily used when both input and output variables of a system are known, so that a mapping function can be learned (Y=f(x)). The main goal, however, is to approximate that mapping function in a way that output variables can be accurately predicted whenever new input data (i.e. unlearned data) is available.

* Unsupervised learning: unlike supervised learning, unsupervised learning lacks of any mapping function, since output data is either unknown or hard to obtain. Therefore, unsupervised algorithms are designed to discover the optimal structure or relationships between different input/outputs.

### Supervised learning

The implementation of a supervised learning method for exploiting the knowledge of ∆C(s,n) has two main objectives. First of all, the knowledge itself allows the identification of the limits of ∆C(s,n) and its overall behaviour amongst different traffic load situations. This leads to the second goal, which aims to facilitate the implementation of the unsupervised learning AC method. Since there are 4 variables to self-optimize (i.e. ∆C(1,1), ∆C(1,2), ∆C(2,1) and ∆C(2,2)), and the time to converge to the optimal solution could be excessively high, supervised learning will
be applied in some ∆C(s,n) variables for simplicity’s sake, and the left ones will be selected to be optimized.

For the scope of this work, an Adaptive Neuro-Fuzzy Inference System (ANFIS) is proposed as a supervised learning technique.  ANFIS is a kind of ANN that incorporates a Takagi-Sugeno fuzzy inference engine, which only produces a single output after the defuzzification stage (i.e. one of the ∆C(s,n)). On the other hand, 4 inputs are considered, corresponding to the offered loads of each tenant in each cell, taken directly from the environment/network simulator. Moreover, the fuzzy inference system (FIS) can incorporate two data clustering types: grid partition and subtractive clustering. The latest is considered, in which each input has as many membership functions as the number of clusters identified. As an example, 10 clusters are identified in Figure 4.1, although even more or less number of clusters
could be found, considering the trade-off between training error and training time.


![Subtractive clustering technique (Cluster’s radius of influence = 0.65)](https://drive.google.com/uc?export=view&id=12fldon7BnN2Gs_PVaDQz5gFwN7R06tDR)                                                            
                                                                        _Figure 4.1: Subtractive clustering technique (Cluster’s radius of influence = 0.65)_

The overall proposed learning scheme is illustrated below (Figure 4.2).

![Supervised learning scheme aimed to exploit ∆C(s,n) knowledge](https://drive.google.com/uc?export=view&id=1jkMCd69TjGvO_qGCQHqt80t_o11-mhXW)                                                            
                                                                        _Figure 4.2: Supervised learning scheme aimed to exploit ∆C(s,n) knowledge_

Finally, once the input/output dataset has been trained through the aforementioned scheme, knowledge of ∆C(s,n) is available to precisely (>99%) exploit unlearned input data. A few representations of ∆C(s,n) as a function of different offered loads are shown in Figure 4.3.

The next step would be to retrieve the optimal value of ∆C(s,n) given a certain traffic load conditions in each optimization iteration of the unsupervised learning scheme, leaving a particular ∆C(s,n) to be self-optimized, just for the sake of simplicity.

![∆C(s,n) as a function of T1 offered load (Mb/s) in both cells](https://drive.google.com/uc?export=view&id=1rvLD0-sAyMY0PDRy115tAHrwZc0PqtSG)                                                            
                                                                        _Figure 4.3: ∆C(s,n) as a function of T1 offered load (Mb/s) in both cells_

### Unsupervised learning (Fuzzy Q-learning)

In order to achieve self-optimization, each distributed agent must know what parameter tuning action should be performed in accordance to the current operation state. In the following lines, a brief review regarding the basics of fuzzy Q-learning is presented.

Shortly, Q-learning is a RL technique whose objective is to maximize a cumulative reward by taking actions in an environment. Q-learning builds up incrementally a Q-function, denoted as Q(s, a), by estimating the discounted future rewards for taking actions a from given states s. A fuzzy version of Q-learning is considered in this work in order to inherit the benefits of fuzzy theory. Basically, fuzzy Q-learning allows to discretize the state and action spaces in order to avoid dealing with continuous and thus complex spaces.

The architecture of the self-optimization procedure is shown in Figure 4.4, which is clearly distributed. Besides the optimiser Q-Learning block, which updates the Q-function accordingly to the reward obtained, the fuzzy logic controller manages the set of environment states as its inputs (i.e. offered traffic loads and ∆C(s, 1)) and the set of actions as its outputs (i.e. increment of ∆C(s, 1)). Initially, it was planned to self-optimize both ∆C(s, 1), leaving ∆C(s, 2) to be optimized through supervised learning. Nevertheless, as the optimization time was incredibly high, it was decided to leave ∆C(1, 1) as the only variable to be self-optimized.

![Architecture of the proposed self-optimization procedure](https://drive.google.com/uc?export=view&id=1_GJK7g_YfuMBa9EJZ0SyROGFejUCBKMi)                                                            
                                                                        _Figure 4.4: Architecture of the proposed self-optimization procedure_

Next, the fuzzy Q-learning algorithm is presented with all its details.

First of all, let’s define the concept of q-value. For each rule of the FIS, _a[i, j]_ is defined as _j_-th action of rule _i_ and _q[i, j]_ as its associated quality value (q-value). Therefore, the higher value of _q[i, j]_, the higher the trust for the corresponding tuning action selected.

To initialize the q-values in the algorithm, the following straightforward criteria is used:

<img src="https://drive.google.com/uc?export=view&id=1IDj11WxLi4S17sH6i4e8muIqUr5dgHy9" width="360">

where _q[i, j]_ is the associated q-value to the rule _i_ and action _j_. _N_ is the total number of rules and _A_ is the number of available actions per rule.

Now, for each activated rule (i.e. those with some non-zero degree of truth), an action is selected following an exploration/exploitation policy (e.g. ε-greed method). The agent should select the actions which produced highest rewards in the past. Nevertheless, the agent learns such action’s performances by trying the actions that have not been selected before. Then, besides exploitation phase, an exploration policy should be considered in order to track the unexplored actions that yield maximum long term reward. In particular, the ε-greed method is defined as follows:

<img src="https://drive.google.com/uc?export=view&id=1sAaCALn3-7fE0Xr7-MzSMAFMSvftHmbR" width="420">

where _a_i_ is the specific action for the rule _i_ and _ε_ is the learning rate of the exploration/exploitation policy. Usually, _ε_ is not fixed along the optimization process. Instead, it progressively diminishes down to values close to zero, meaning that the exploration of potential actions decreases as well.

Then, the global action to be executed is determined by:

<img src="https://drive.google.com/uc?export=view&id=1VFO8ABdV7zm340P7cGS161G-cPG9sODs" width="360">


where _a_ is the parameter tuning action and _α_i(s(t))_ is the activation function for the rule _i_. In other words, _α_i(s(t))_ represents the degree of truth of an input state _s(t)_ in the _t_-th iteration:

<img src="https://drive.google.com/uc?export=view&id=1KXUw70ggayThK0EzoMZ2r2Hi8iq8dFmp" width="360">


where _M_ is the number of FIS inputs and _µ_ij (x_j(t))_ is the membership function value for the _j_-th input and the _i_-th rule. For instance, considering the first rule where the four inputs are labelled as low (L), the activation function is given by:

<img src="https://drive.google.com/uc?export=view&id=1Q3O3jVmgDj6TK0ctEi_7XWQ9mYd8ufrg" width="500">


The shapes of the membership functions are illustrated in Figure 4.5. For the offered traffic loads of both tenants, three gaussian membership functions are selected, labelled as Low (L), Medium (M) and High (H), respectively. For the ∆C(s, 1), two edged trapezoidal and one triangular membership functions are used. Note that there are multiple options when choosing an appropriate shape of membership functions.

![Fuzzy membership functions](https://drive.google.com/uc?export=view&id=1uKpFTz8BFWKqiEaS9NxjVyzHsj0kx85g)                                                            
                                                                        _Figure 4.5: Fuzzy membership functions_

The Q-function can be then calculated from the activation functions and the q-values of the different rules:

<img src="https://drive.google.com/uc?export=view&id=10NLV3vK8dLHAsg8APKP2YxYMbERboSFY" width="360">


where _Q(s(t), a(t))_ is the value of the Q-function for the state _s_ and action _a_.

The next step involves leaving the system to evolve to the next state _s(t + 1)_.

At this point, the reinforcement signal _r(t + 1)_ is observed. In this work, the following reinforcement signal is considered:

<img src="https://drive.google.com/uc?export=view&id=1JQ-RWsFGDujRRmQ-PA6QlBK0A2JvwDjb" width="360">


where _r(t)_ is the overall reinforcement signal itself, _r1(t)_ and _r2(t)_ are the reinforcement signal contributions of both tenants along the two cells, and _k1_ is a constant parameter. Specifically, _r_i(t)_ signals are computed as follows:

<img src="https://drive.google.com/uc?export=view&id=19pPDZShlIH7bLeJ-nlmUc-vOAR1MbTOI" width="360">


where _k2_ and _k3_ are constant parameters and _Pblock(Ti)_ is the blocking probability of the _Ti_ tenant in the whole scenario. The parameters used to compute out the reinforcement signal can be found in the following table. Furthermore, an illustration of the reinforcement signal is shown in Figure 4.6. It can be observed that when the blocking probability of both tenants are zero, the reinforcement or reward obtained is maximum (i.e. equal to 1).

<img src="https://drive.google.com/uc?export=view&id=1dDmgVe7mBQulknalW3DaODQBjzb9AGa2" width="360">

![Reinforcement signal](https://drive.google.com/uc?export=view&id=1TBQ6oP4_Wvw2QeAFn7mAwzm7IVccFc0v)                                                            
                                                                        _Figure 4.6: Reinforcement signal_

Once the reinforcement signal of the next state _r(t + 1)_ has been observed, the value of the new state denoted by _Vt(s(t + 1))_ can be computed as:


<img src="https://drive.google.com/uc?export=view&id=1EYzIifAOX5WcSk7FnMAdTRSgsIq7meJK" width="360">

The error signal between consecutive Q-functions will be useful to update the q-values. It is given by:



where _∆Q_ is the error signal, _r(t + 1)_ is the reinforcement signal, _γ_ is the discount factor and _Q(s(t), a(t))_ is the Q-function of the previous state. _γ_ is set to 0.7, thus considering more importantly long term rewards.

Finally, the q-values can be updated by an ordinary gradient descent method:

<img src="https://drive.google.com/uc?export=view&id=1zpFiOr4fnSxB9zeIrhUquYXO3VeTglWF" width="360">
<img src="https://drive.google.com/uc?export=view&id=19wMnxdG4UAvTLPlB-lw5_ixmplmkXUPO" width="360">

where _η_ is the learning rate, whose value is set to 0.5, meaning that older information is considered as important as newly one.

The aforementioned process is repeated from the action selection until the convergence is achieved.

The tables below summarizes the main configuration and optimization parameters used in the proposed simulation scenario. As a reminder, the number of states corresponds to the total number of rules, and the actions (∆C(s, n) = a + ∆C(s, n)) available for each rule are chosen to be as follows: one increment (+0.05), its homologous decrement (-0.05), and the no-change action (0).

<img src="https://drive.google.com/uc?export=view&id=14YMxPUdqMDssVYPDuGfBamHbJOxv-Gum" width="360">
<img src="https://drive.google.com/uc?export=view&id=1UhMLe-rVRWjCFQp2w1YShY6mc01p37gN" width="360">

As observed in Figure 4.7, the exploration actions can be noticed as some of the reinforcement signals do not yield even near the maximum reward. Therefore, it is ensured that the whole state-action space is completely (or almost) checked.

![Simulated reinforcement signal after 500 epochs](https://drive.google.com/uc?export=view&id=1fRHEZTUhWiv0WfP8Hh46qy7GYCRRF-fC)                                                            
                                                                        _Figure 4.7: Simulated reinforcement signal after 500 epochs_

The best consequent for each rule is determined by the highest action q-value. The table below shows three particular rules with three different actions.

<img src="https://drive.google.com/uc?export=view&id=1hCHRRA6bnRv_gNMmLo2Rd0NKYFzTrG7k" width="360">

Figure 4.8 illustrates how the best consequent for the 14-th rule is selected. It can be observed that the highest q-value across the whole optimization process corresponds to the no-change action (i.e. 0), meaning that, in the mid-long term, the mentioned action will yield higher rewards. Regarding rules 32 (Figure 4.9) and 41 (Figure 4.10), the best actions to execute are the increase of ∆C(1, 1) by 0.05 and vice versa, respectively.

![q-values evolution for rule 14](https://drive.google.com/uc?export=view&id=1mtD-bd4LL9KVR1TZ71pnCHmsQzbRXt7m)                                                            
                                                                        _Figure 4.8: q-values evolution for rule 14_

![q-values evolution for rule 32](https://drive.google.com/uc?export=view&id=1M0HEaOVd2TNBNoj4ItJRv4HZyRmaujRm)                                                            
                                                                        _Figure 4.9: q-values evolution for rule 32_

![q-values evolution for rule 41](https://drive.google.com/uc?export=view&id=1rSHfTXdLjPMJ1N05FyesNMpgY5ggolC1)                                                            
                                                                        _Figure 4.10: q-values evolution for rule 41_

Once the fuzzy inference rule base acquired by the proposed algorithm is built, the network performance can be evaluated. In this particular case, the blocking probability of each tenant and each cell is selected as a network performance measurement. Additionally, the results given by the proposed fuzzy Q-learning algorithm are compared with the reference case in which ∆(s, n) is fixed to 0 (denoted as ’NoDelta’ case).

Figure 4.11 shows the blocking probability per cell and tenant in the exploitation/exploration phase. It is observed that substantial improvements are achieved by Fuzzy Q-learning approach with respect to the fixed configuration (’NoDelta’), especially in the T1 domain. Furthermore, Figure 4.12 illustrates the differences between fully exploiting the system (fixed ε = 0) and using a exploitation/exploration trade-off (initial ε = 0.9, with a decreasing rate of 1/650 per epoch). As expected, the network performance is slightly better when exploration is not taken into account. Nevertheless, this work considers any potential action which could yield higher rewards in the future, hence the second approach applies.

![q-values evolution for rule 41](https://drive.google.com/uc?export=view&id=1Dt6SiCxwtcpBtr2DY4PwT5b2WPhPmmCs)                                                            
                                                                        _Figure 4.11: Blocking probability per cell and tenant in the exploitation/exploration phase (initial greed factor ε = 0.9)_

![q-values evolution for rule 41](https://drive.google.com/uc?export=view&id=1pSEZfNKPqA2SufToIeoBAM7DsIRBrWpE)                                                            
                                                                        _Figure 4.12: Blocking probability per cell in the exploitation (fixed greed factor ε = 0) and exploitation/exploration phase (initial greed factor ε = 0.9)_

Finally, the exact values of the simulation, for the cell 1 and cell 2, are shown in the next tables.

<img src="https://drive.google.com/uc?export=view&id=https://drive.google.com/open?id=1EzgB3D6uYsZl-VOCZ4S83Fx-c_WrueE_" width="360">
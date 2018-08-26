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

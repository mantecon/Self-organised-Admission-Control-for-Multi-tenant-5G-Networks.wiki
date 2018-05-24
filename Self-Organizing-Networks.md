Self-Organizing Networks are defined as a set of use cases covering all aspects of network operation, from network planning to maintenance activities. SONs will lead network intelligence and network management features in order to seamlessly automate the configuration and optimization of wireless networks.

In order to justify the need of implementing SONs in the future 5G networks, the term degrees of freedom (DoF) will be shortly introduced. System’s DoF are defined as the amount of parameters which can be tweak in any wireless network.

The implementation of newer radio access technologies (RATs) exponentially increases the number of DoF as follows (logarithmic scale):

* New system DoF → x20-30 old system DoF
* New system density → x4 old system density
* New DoF/km2 → x100 old DoF/km2 (x2 orders of magnitude)

Some basic examples of DoF are: transmit power, carrier frequency, to which cell a handover should be performed, time delay until a handover is executed, etc.

Nevertheless, it is not just an increase of DoF that can be optimized in a single RAT, but also in all the available technologies that are operating at the same time (e.g. GSM/UMTS/LTE/LTE-A). At this point, the concept of Heterogeneous Networks (HetNets) arises.

HetNets are defined as a wireless networks holding a vast variety of RATs, formats of cells and many other aspects, aiming to combine them to operate in a seamless way. Hence, the DoF increase significantly with the emerging HetNets and thus, the probability that things go wrong (e.g. coverage outages, handover failures).

The probability that any system fails is directly related to the DoF. For instance, LTE has around 1500 DoF, meaning that its cumulative-time system failure probability Pr would be close to 1 since the network deployment (Figure 2.1), considering that its DoF are highly dependent among themselves (i.e. series system). In other words, the system is likely to fail from the very beginning if nothing is done in order to prevent it.

![S. Yang, D. Frangopol, and L. Neves, “Service life prediction of structural systems
using lifetime functions with emphasis on bridges,”
Reliability Engineering &
System Safety
, vol. 86, no. 1, pp. 39–51, 2004.](https://drive.google.com/uc?export=view&id=1ooeiQTK_B9fgMtdkXWNJqdDgp0HyR_AF)                      
                                          Figure 2.1 _Cumulative system failure probability as a function of time [1]_

SONs aim to mitigate the consequences of DoF within HetNets and improve the scalability of the whole system, by reducing the lifecycle cost (O/CAPEX) and by dynamically optimizing the radio network performance during operation (e.g. improved user experience). Figure 2.2 illustrates the impact of employing SON functionalities in the different stages of a typical wireless operator’s workflow.

![R. Razavi, S. Klein, and H. Claussen, “A Fuzzy reinforcement learning approach
for self-optimization of coverage in LTE networks,”
Bell Labs Technical Journal
,
vol. 15, no. 3, pp. 153 – 175, 2010. DOI: 10.1002/bltj.20463.](https://drive.google.com/uc?export=view&id=1-8S9CVOw6gY968p0GlBorEYfvH4qt-8I)                                                                                
                                            Figure 2.2 _Impact of SON functions on a typical wireless operator’s workflow_ [2]


[1] _S. Yang, D. Frangopol, and L. Neves, “Service life prediction of structural systems using lifetime functions with emphasis on bridges,” Reliability Engineering & System Safety , vol. 86, no. 1, pp. 39–51, 2004._

[2] _R. Razavi, S. Klein, and H. Claussen, “A Fuzzy reinforcement learning approach for self-optimization of coverage in LTE networks,” Bell Labs Technical Journal, vol. 15, no. 3, pp. 153 – 175, 2010. DOI: 10.1002/bltj.20463._
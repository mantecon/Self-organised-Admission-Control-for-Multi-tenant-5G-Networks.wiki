### Definition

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

Besides the above described answers to the main questions "what are SONs?" and "why are they needed?", it is worth to mention three important elements of SONs:

* Elements of autonomous. As the number of base stations (e.g. home-evolved NodeBs or femtocells) will be at least quadruplicated by the time 5G is implemented, there rises a need to configure and manage them with the least
possible human interaction, hence further reducing both capital and operational expenditure costs, from a network operator point of view.
* Elements of intelligence/cognition. A system is intelligent, if it is able to operate under conditions it was not originally designed for. A threshold based system is not well suited for the upcoming 5G networks since there is
no intelligence in that, it is just deterministic. Hence, SONs are required to adapt, learn and build intelligence on prior observation.
* Elements of optimality. Despite large DoF, SON has to be (close to) optimal. For instance, SON could have an outstanding RF physical layer technology which underperform due to poor resource management, thus moving its performance to an undesired (sub-optimal) region.

### Architectures

An additional question regarding SON operation may arise: where is self-organization carried out? Or in other words:
where are the decisions taken?

There are four identified levels of SON execution (i.e. architectures), which are shown in Figure 2.3 and briefly described next:

* Localised. Autonomous SON execution based on purely local information at (Home)eNodeB and the User Equipments (UEs) associated with that (H)eNB. An example of a SON feature running through a localised architecture could be the following one: an UE reports to its eNB through the link quality indicator that it has a very weak field strength. The associated eNB would take the local decision of downgrading the modulation index, meaning that there is no need in involving a central entity placed hundred of kilometres away.
* Distributed. Autonomous SON execution based on information exchanged with neighbouring (H)eNB (e.g.  via X2 interface).  A particular example to justify the use of a distributed architecture would be the SON feature of
load balancing: if a distributed eNB is heavily loaded, it can request to its neighbours their situation in terms of traffic load. If the request is favourable, the affected eNB could handover some users to the requested cells.
*Centralized. Decision taking based on fairly complete system information. An optimal SON algorithms are required in order to manage large amounts of collected information and extract meaningful conclusions about the state of the network.
* Hybrid. Any mixture of the above mentioned levels of SON execution. It is usually the best fitted approach for many applications, as it handles well the trade-off amongst the aforementioned architectures.


![M. Dohler, “5G Ultra-High Capacity Network Design With Rates 10x LTE-A,”
IEEE ComSoc Distinguished Lectureship Tour Texas/Arizona USA
, 2012.](https://drive.google.com/uc?export=view&id=1_aepRHan-I8KPzFZNvw2j3CAPawFF1-1)                                                                                                         
                                                                    Figure 2.3 _The four levels of SON execution_ [3]

Each architecture approach has its own advantages and drawbacks. SON features running towards localised architectures are much quicker in terms of execution, since there is no need to feed the information to central entities.  Furthermore, both distributed and localised approaches are less prone to the single point of failure. On the other
hand, moving towards centralized architectures, Mobile Network Operators (MNOs) are able to collect a vast amount of information about the state of their networks, meaning that they are able to take better decisions.

### Self-X Functions

To end up this chapter, a small introduction about the current Self-X functions, also known as 3GPP SON features, is shortly presented.

The already well known purpose of SONs is to seamlessly integrate network planning, configuration and optimization into a single automated process, requiring minimal manual intervention in the lifecycle of the network. Hence, the introduction of SON features (Figure 2.4) will allow mobile operators to reduce their operating costs while
minimizing human errors. More specifically, there are three main Self-X functions proposed by the 3GPP:

* Self-Configuration. Automation of the processes involving newly deployed cells, such as their configuration and authentication, besides the adjustment of their parameters (e.g.  transmission power, inter-cell interference), in a
plug and play fashion. Moreover, preceding the aforementioned procedure, a Self-Planning stage (e.g. ascertaining cell locations) is usually considered within the Self-Configuration feature as well.

* Self-Optimization. Ability of the network to keep improving its performance in terms of coverage, capacity and service quality, by iteratively optimizing the different network settings, taking into account the radio characteristics, traffic dynamics and user demands, among other aspects. Many Self-Optimization use cases are envisaged for future mobile networks, such as the ones proposed by the 3GPP, which are mainly focused on aspects concerning load balancing, power adaptation, neighbourhood maintenance and mobility management, or the ones discussed in SOCRATES/NGMN projects, in which QoS optimization (e.g. admission control, congestion control) is the principal research topic.

* Self-Healing. Set of processes designed to allow seamless maintenance and enable network to recover from failures in an autonomous fashion. In fact, autonomous re-configuration is considered as an important feature of Self-Healing
in HetNets. By studying the behaviour of users and observing the changes of network conditions, HetNets will require from real-time re-configurations without termination of mobile services.

![X. Wang, X. Li, and V. Lueng, “Artificial Intelligence-Based Techniques for Emerging Heterogeneous Network:  State of the Arts, Opportunities, and Challenges,” IEEE Access , vol. 3, pp. 1379 – 1391, 2015. DOI: 10.1109/ACCESS.2015.2467174.](https://drive.google.com/uc?export=view&id=1hiqpI6JtvVmw0LSGR-RUtfRVGGhjAqWj)    
                                                                               Figure 2.4 _Self-X Functions for HetNets_ [4]                                           
____________________________________

[1] _S. Yang, D. Frangopol, and L. Neves, “Service life prediction of structural systems using lifetime functions with emphasis on bridges,” Reliability Engineering & System Safety , vol. 86, no. 1, pp. 39–51, 2004._

[2] _R. Razavi, S. Klein, and H. Claussen, “A Fuzzy reinforcement learning approach for self-optimization of coverage in LTE networks,” Bell Labs Technical Journal, vol. 15, no. 3, pp. 153 – 175, 2010. DOI: 10.1002/bltj.20463._

[3] _M. Dohler, “5G Ultra-High Capacity Network Design With Rates 10x LTE-A,” IEEE ComSoc Distinguished Lectureship Tour Texas/Arizona USA, 2012._

[4] _X. Wang, X. Li, and V. Lueng, “Artificial Intelligence-Based Techniques for Emerging Heterogeneous Network:  State of the Arts, Opportunities, and Challenges,” IEEE Access , vol. 3, pp. 1379 – 1391, 2015. DOI: 10.1109/ACCESS.2015.2467174._
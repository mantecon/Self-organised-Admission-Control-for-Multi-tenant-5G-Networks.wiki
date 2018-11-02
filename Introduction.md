The upcoming generation of mobile communication systems, formerly known as 5th Generation (5G), is expected to be available in 2020 with around 8 billion of worldwide mobile subscriptions. The irruption of the 1st Generation (1G) of wireless cellular technology changed the world by connecting _people to people_, instead of connecting _places to places_. Now, due to the overwhelming increase of smart devices and the advent of the Internet of Things (IoT), 5G will aim to connect _everything to everything_.

Unlike its predecessors, 5G will be conceived as a set of technologies that are both efficient and economical in terms of Key Performance Indicators (KPIs). Specifically, from an operator’s perspective, the following capital KPIs will be considered: capacity, quality of service (QoS), capital expenditure (CAPEX) and operational expenditure (OPEX). On the other hand, from an end user’s point of view, the associated KPIs mainly include: seamless connectivity, perception of almost infinite capacity (i.e. negligible latency) and the cost of service.

In order to cope with the unavoidable demand increase of network capacity, three solution approaches are envisaged. As illustrated in Figure 1.1, the projected capacity growth in 5G, with respect its predecessor 4G, comes by either improving the spectral efficiency of wireless technologies (3x-5x), by allowing more spectrum allocation (5x-10x), by deploying more network nodes (40x-50x), or by harnessing together the three aforementioned approaches (a total of 600x-2500x capacity increase). It is also observed that the operational complexity of future 5G networks will scale linearly only with the network densification, since the other two capacity growth dimensions are expected to mostly affect the complexity of hardware design. Considering that 4G networks have typically 1500 parameters to be configured and optimized (later on defined as degrees of freedom), and 5G networks are expected to have around 2000, simple calculations lead to a (2000/1500 x (40x-50x)) ≈ 53x-67x increase in operational complexity.

![A. Imran, A. Zoha, and A. Abu-Dayya, “Challenges in 5G: how to empower
SON with big data for enabling 5G,”
IEEE Network
, vol. 28, no. 6, pp. 27 – 33,
2014. DOI: 10.1109/MNET.2014.6963801.](https://drive.google.com/uc?export=view&id=1jw4RZ2c5BANpWuc5BlFaiiaRP1W_qDnX)                                                                                              
                                                       _Figure 1.1 Dimensions of projected capacity growth in 5G_ [1]

In the emerging wireless landscape, 5G networks will be required to be fully self-organizing with end-to-end network behaviour intelligence to ensure a profitable business model. In this context, the introduction of a self-organizing network (SON) engine will enable the exploitation of artificial intelligence mechanisms for the efficient management of network resources, that will allow users to perceive seamless and limitless connectivity. Hence, SONs clearly aim to reduce OPEX, by replacing the classic manual configuration, post-deployment optimization and maintenance in cellular networks with self-configuration, self-optimization and self-healing features.

Current SONs for 4G, 3G and even 2G networks usually follow the methodology illustrated in Figure 1.2, in which spatio-temporal knowledge (obtained through e.g. OAM reports, drive tests, etc.) is fully or at least partially available. For example, the location of potential coverage holes or handover ping-pong zones are assumed to be known by the SON engine. Nevertheless, the current SON approach should not be considered in future 5G networks, as it does not provide dynamic models to predict system behaviour in a live-operation fashion in order to meet the stringent latency requirements of the upcoming mobile generation.
  
![A. Imran, A. Zoha, and A. Abu-Dayya, “Challenges in 5G: how to empower
SON with big data for enabling 5G,”
IEEE Network
, vol. 28, no. 6, pp. 27 – 33,
2014. DOI: 10.1109/MNET.2014.6963801.](https://drive.google.com/uc?export=view&id=1-w4W6EhVtbOXWdHCHsJBeHm2z1nMVMuS)                                                                                    
                                                       _Figure 1.2 Dimensions of projected capacity growth in 5G_ [1]



Another important matter regarding 5G networks operation will be shifting from reactive to proactive SON. Current SON functions usually have a reactive behaviour, meaning that they are triggered when a problem has occurred. The actions of observing the environment, diagnosing the problem and executing the compensating action involve to spend a valuable operation time which is not compatible with the 5G targeted latency requirements. Therefore, the SON paradigm has to be shifted from reactive to proactive. This transformation leads to the premise of predicting the problems beforehand, by inferring network-level intelligence to take preemptive actions to resolve the issue before it occurs.

A possible framework for 5G SON is depicted in Figure 1.3. It is observed that big data, which can be briefly defined as the huge amount of information available from the different sources of the mobile network, is the main feature that make future SONs distinct from legacy cellular systems. The sources of big data for 5G SONs can be split in three main network-level layers: subscriber-level data (e.g. call success rate, call drop ratio, speech quality, IP traffic flow), cell-level data (e.g. received interference power, thermal noise power, channel baseband power) and core-network-level data (e.g. historical alarms logs, device configuration records, authentication). Besides data collection, the introduction of machine learning and data analytics tools allows the automatic transformation from big (raw) data to right (meaningful) data. Once the right data is available, system and user behaviour models can be extracted and be delivered to the SON engine to perform the appropriate SON functions.

![A. Imran, A. Zoha, and A. Abu-Dayya, “Challenges in 5G: how to empower
SON with big data for enabling 5G,”
IEEE Network
, vol. 28, no. 6, pp. 27 – 33,
2014. DOI: 10.1109/MNET.2014.6963801.](https://drive.google.com/uc?export=view&id=1IuDK3K2tEHnftHwmm3UfEYFaisxHYzHu)                                                                                    
                                                       _Figure 1.2 Expected framework for future 5G SON_ [1]


____________________________________

[1] _A. Imran, A. Zoha, and A. Abu-Dayya, “Challenges in 5G: how to empower SON with big data for enabling 5G,”_
_IEEE Network, vol. 28, no. 6, pp. 27 – 33, 2014. DOI: 10.1109/MNET.2014.6963801._




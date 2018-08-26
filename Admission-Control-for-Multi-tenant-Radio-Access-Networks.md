One of the target goals to be addressed by future 5G architectures is the reduction of both capital and operational costs. The sharing of mobile network infrastructure among service providers (i.e. tenants) would allow the achievement of the expected requirements of the emerging HetNets, in terms of O/CAPEX, respectively. Additionally, the deployment of small cells under a multi-tenancy basis is another key component to be introduced in the future 5G networks. Within this framework, the implementation of neutral host models offering Small Cell as a Service (SCaaS) is regarded as an interesting approach to stimulate multi-operator small cells. SCaaS models will enable cost savings through multi-operator deployments, while avoiding conflicts of interest within MNOs.


![3GPP TS 23.251 v13.1.0, “Network Sharing; Architecture amd functional description (Release 13),” 2015.](https://drive.google.com/uc?export=view&id=12Ppy6zuwSia6SCLD_8lXtWyEbH2Oshlu)                                                            
                                                                        _Figure 3.1: (a) Multi-Operator Core Network and (b) Gateway Core Network_ [1]

In order to provide network sharing functionalities in the well known legacy network infrastructures, two main architectures have been already proposed by the 3rd Generation Partnership Project (3GPP). As illustrated in Figure 3.1, the Multi-Operator Core Network (MOCN) aims to directly connect a shared RAN to each of the multiple operator core networks, whereas the Gateway Core Network (GWCN) considers a shared core network instead. Note that the GWCN approach has its costs reduced compared with MOCN, but it has less flexibility and, therefore, it may reduce the level of differentiation amongst operators.

Admission Control, from now onwards denoted as AC, is in charge of either accepting or blocking new service requests. The split of radio resources among tenants at AC level seamlessly controls the acceptance of new bearers of each tenant, rather than scheduling the physical radio resources to packet flows on a per-tenant basis, so it does not require modifications at the lower layers of the protocol stack [2].

### Multi-tenant Admission Control

Considering a multi-tenant RAN, where an infrastructure provider deploys its own network which is shared by multiple tenants, the sharing model and its technical and operational aspects will be detailed through Service Level Agreements (SLAs) between the infrastructure provider and each tenant.

The aforementioned RAN provides data transfer services for the exchange of information between the User Equipment (UE) and the mobile core network, namely known as Radio Access Bearers (RABs) in UMTS or Evolved-RAB (E-RAB) in LTE. Moreover, an End-to-End data service may have a certain QoS attributes (e.g. transfer delay, maximum bit rate or guaranteed bit rate).

The AC function for multi-tenant RAN, which is executed at each involved cell, decides whether the establishment request of a new RAB is accepted or rejected. This decision should be made by considering three main factors: the overall resource utilisation in the cell, the QoS requirements of already active RABs and the requirements of a new RAB request.

The proposed multi-tenant AC algorithm is formulated based on the following main statements:
* As specified in the SLA terms, the capacity assigned to the tenant that request the RAB set-up has to be considered in the admission/rejection decision.
* The admission/rejection decision has to take into account the actual Resource Block (RB) utilisation as well. RBs determine the number of required radio resources at the physical layer and, due to the stochastic behaviour of the radio channel, they can only be statistically estimated. Therefore, in order to decide whether the capacity at the physical layer is enough to support the bit rate requirements of the new RAB, RB utilisation has to be considered.

For more in-depth analysis of the chosen algorithmic solution and its performance evaluation, please refer to the full document which can be found [here](https://upcommons.upc.edu/handle/2117/114740?locale-attribute=en) (Chapter 4, p.29). 

______________________________________

[1] _3GPP TS 23.251 v13.1.0, “Network Sharing; Architecture amd functional description (Release 13),” 2015._

[2] _J. Pérez-Romero, O. Sallent, R. Ferrús, and R. Agustí, “Admission control for multi-tenant Radio Access Networks,” IEEE International Conference on Communications Workshops (ICC Workshops), 2017.   DOI:
10.1109/ICCW.2017.7962801._
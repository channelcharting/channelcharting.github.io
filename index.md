
## What is Channel Charting?

**Channel charting** learns a mapping from channel state information (CSI) to a so-called **channel chart** in which nearby datapoints indicate nearness in real space. In other words, the learned channel chart captures the nearby spatial geometry of the transmitting user equipments (UEs), effectively encoding relative (or logical) UE locations. Channel charting is self-supervised as the mapping from CSI to the channel chart is learned only using a database of passively collected CSI information. Such a data-driven localization approach has the advantages of being scalable and avoiding reference location information, e.g., from global navigation satellite systems (GNSSs). The self-supervised nature of channel charting also avoids the need for line-of-sight (LoS) propagation conditions or (costly) measurement campaigns, while enabling the infrastructure basestations or access points to perform cognitive and predictive radio access network (RAN) tasks which are tied to UE location. 

### Typical Channel Charting Pipeline 

![channel charting pipeline](images/channel_charting_pipeline.png)

An infrastructure basestation (BS) or access point (AP) *passively* collects high-dimensional CSI (describing complex-valued frequency and time coefficients at possibly multiple antennas) from a large number transmitting UEs and/or UE locations. The BS or AP then extracts CSI features, which describe large-scale fading properties contained in the collected CSI. Finally, dimensionality reduction (DR)-techniques are applied to the CSI-feature database in order to learn a low-dimensional description, which is the **channel chart**. The channel chart has the key property that nearby points correspond to nearby locations in real space. 

### Typical Channel Chart from Real-World Measurements

![channel charting pipeline](images/real_channel_chart.png)

The above figure shows channel charting results obtained from real-world measurements (240,000 CSI samples) acquired with a 32-antenna BS operating at 2.5 GHz. The left part shows the measurement campaign consisting of a loop-shaped path acquired over 20 minutes with four quadrants colored differently. The right part shows the resulting channel chart obtained using a triplet-loss-based neural network. One can see that local geometry is very well preserved in the channel chart. Consequently, tracking user equipments in the channel chart will enable location dependent tasks in a purely self-supervised fashion. *The above figure is courtesy of Ferrand, Decurninge, Ordoñez, and Guillaud, 2021.*  

* * *

## Publications

2018 

* C. Studer, S. Medjkouh, E. Gönültaş, T. Goldstein, and O. Tirkkonen, "<a href="https://ieeexplore.ieee.org/abstract/document/8444621">Channel Charting: Locating Users Within  the Radio Environment Using Channel State Information</a>," IEEE Access, Vol. 6, pp. 47682-47698, Aug. 2018

* J. Deng, S. Medjkouh, N. Malm, O. Tirkkonen, and C. Studer, "<a href="https://www.research-collection.ethz.ch/handle/20.500.11850/461322">Multipoint Channel Charting for Wireless Networks</a>," 52nd Asilomar Conference on Signals, Systems, and Computers, Oct. 2018

* S. Medjkouh, E. Gönültaş, T. Goldstein, O. Tirkkonen, and C. Studer, "<a href="https://research.aalto.fi/files/32490889/ELEC_Tirkkonen_Unsupervised_Charting_Globecom.pdf">Unsupervised Charting of Wireless Channels</a>," IEEE Global Communications Conference (GLOBECOM), Dec. 2018

2019 

* T. Ponnada, J. Al-Tous, O. Tirkkonen, and C. Studer, "<a href="https://www.research-collection.ethz.ch/handle/20.500.11850/461386">An Out-of-Sample Extension for Wireless Multipoint Channel Charting</a>," Intl. Conference on Cognitive Radio Oriented Wireless Networks, June 2019

* P. Huang, O. Castañeda, E. Gönültaş, S. Medjkouh, O. Tirkkonen, T. Goldstein, and C. Studer, "<a href="https://arxiv.org/abs/1908.02878">Improving Channel Charting with Representation-Constrained Autoencoders</a>," IEEE 20th Intl. Workshop on Signal Processing Advances in Wireless Communications (SPAWC), July 2019

* E. Lei, O. Castañeda, O. Tirkkonen, T. Goldstein, and C. Studer, "<a href="https://arxiv.org/abs/1909.13355">Siamese Neural Networks for Wireless Positioning and Channel Charting</a>," 57th Annual Allerton Conference on Communication, Control, and Computing (Allerton), Sep. 2019

2020

* C. Geng, J. Huang, and J. Langerman, "Multipoint Channel Charting with Multiple-Input Multiple-Output Convolutional Autoencoder," IEEE/ION Position, Location and Navigation Symposium (PLANS), Apr. 2020, <a href="https://ieeexplore.ieee.org/document/9109875">paywall link</a>

* P. Agostini, Z. Utkovski, and S. Stańczak, "Channel Charting: An Euclidean Distance Matrix Completion Perspective," IEEE Intl. Conference on Acoustics, Speech and Signal Processing (ICASSP), May 2020, <a href="https://ieeexplore.ieee.org/abstract/document/9053639">paywall link</a>

* P. Kazemi, H. Al-Tous, C. Studer, and O. Tirkkonen, "<a href="https://acris.aalto.fi/ws/portalfiles/portal/61183483/SNR_Prediction_in_Cellular_Systems_based_on_Channel_Charting.pdf">SNR Prediction in Cellular Systems based on Channel Charting</a>," IEEE Eighth Intl. Conference on Communications and Networking (ComNet), Oct. 2020

* J. Pihlajasalo, M. Koivisto, J. Talvitie, S. Ali-Löytty, M. Valkama, "Absolute Positioning with Unsupervised Multipoint Channel Charting for 5G Networks," IEEE 92nd Vehicular Technology Conference (VTC2020-Fall), Nov. 2020, <a href="https://ieeexplore.ieee.org/document/9348571">paywall link</a>

* H. Al-Tous, T. Ponnada, C. Studer, and O. Tirkkonen, "<a href="https://www.research-collection.ethz.ch/handle/20.500.11850/452594">Multipoint Channel Charting-Based Radio Resource Management for V2V Communications</a>," EURASIP Journal on Wireless Communications and Networking, Dec. 2020

* P. Ferrand, A. Decurninge, L. G. Ordoñez, and M. Guillaud, "<a href="https://arxiv.org/abs/2005.12242">Triplet-Based Wireless Channel Charting</a>," IEEE Global Communications Conference (GLOBECOM), Dec. 2020

* L. Ribeiro, M. Leinonen, D. Djelouat, and M. Juntti, "Channel Charting for Pilot Reuse in mMTC with Spatially Correlated MIMO Channels,"  IEEE Globecom Workshops, Dec. 2020, <a href="https://ieeexplore.ieee.org/abstract/document/9367434">paywall link</a>

2021

* H. Al-Tous, O. Tirkkonen, and J. Liang, "<a href="https://research.aalto.fi/files/61198785/Al_tous_Adaptive_sector_splitting_based_on_CC_handover_VTC.pdf">Adaptive Sector Splitting based on Channel Charting in Massive MIMO Cellular Systems</a>," 2021 IEEE 93rd Vehicular Technology Conference (VTC2021-Spring), Apr. 2021

* T. Ponnada, H. Al-Tous, O. Tirkkonen, "<a href="https://aaltodoc.aalto.fi/handle/123456789/109604">Location-Free Beam Prediction in mmWave Systems</a>," IEEE 93rd Vehicular Technology Conference (VTC2021-Spring), Apr. 2021

* P. Kazemi, T. Ponnada, H. Al-Tous, Y.-C. Liang, and O. Tirkkonen, "<a href="https://aaltodoc.aalto.fi/handle/123456789/109623">Channel Charting Based Beam SNR Prediction</a>," Joint European Conference on Networks and Communications & 6G Summit (EuCNC/6G Summit), June 2021

* T. Ponnada, P. Kazemi; H. Al-Tous; Y.-C. Liang, and O. Tirkkonen, "<a href="https://aaltodoc.aalto.fi/handle/123456789/109614">Best Beam Prediction in Non-Standalone mm Wave Systems</a>," Joint European Conference on Networks and Communications & 6G Summit (EuCNC/6G Summit), June 2021

* J. Deng, O. Tirkkonen; J. Zhang; X. Jiao, and C. Studer, "<a href="https://research.aalto.fi/en/publications/61112fb1-c1c1-456a-8e86-cda7c56487b8">Network-side Localization via Semi-Supervised Multi-point Channel Charting</a>,"  International Wireless Communications and Mobile Computing (IWCMC), June 2021

* P. Ferrand, A. Decurninge, L. G. Ordoñez, and M. Guillaud, "<a href="https://doi.org/10.1109/JSAC.2021.3087251">Triplet-Based Wireless Channel Charting: Architecture and Experiments</a>," IEEE Journal on Selected Areas in Communications, Aug. 2021

* L. Le Magoarou, "<a href="https://arxiv.org/abs/2104.13184v2">Efficient Channel Charting via Phase-Insensitive Distance Computation</a>," IEEE Wireless Communications Letters, Sep. 2021

* B. Rappaport, E. Gönültaş, J. Hoydis, M. Arnold, P. K. Srinath, and C. Studer, "<a href="https://arxiv.org/abs/2110.11279">Improving Channel Charting using a Split Triplet Loss and an Inertial Regularizer</a>," IEEE 17th International Symposium on Wireless Communication Systems (ISWCS), Sept. 2021

* L. Ribeiro, M. Leinonen, H. Al-Tous, O. Tirkkonen, and M. Juntti, "<a href="https://arxiv.org/abs/2104.11978">Exploiting Spatial Correlation for Pilot Reuse in Single-Cell mMTC</a>," IEEE 32nd Annual International Symposium on Personal, Indoor and Mobile Radio Communications (PIMRC), Sep. 2021

* Q. Zhang and W. Saad, "<a href="https://arxiv.org/abs/2108.08241">Semi-Supervised Learning for Channel Charting-Aided IoT Localization in Millimeter Wave Networks</a>," IEEE Global Communications Conference (GLOBECOM), Dec. 2021

* I. Karmanov, F. G. Zanjani, I. Kadampot, S. Merlin and D. Dijkman, "<a href="https://arxiv.org/pdf/2107.01002.pdf">WiCluster: Passive Indoor 2D/3D Positioning using WiFi without Precise Labels</a>," IEEE Global Communications Conference (GLOBECOM), Madrid, Spain, Dec. 2021

2022

* P. Agostini, Z. Utkovski, S. Stańczak, A. A. Memon, B. Zafar, and M. Haardt, "Not-Too-Deep Channel Charting (N2D-CC)," IEEE Wireless Communications and Networking Conference (WCNC), Apr. 2022, <a href="https://ieeexplore.ieee.org/abstract/document/9771913">paywall link</a>

* P. Kazemi, H. Al-Tous, C. Studer, and O. Tirkkonen, "<a href="https://research.aalto.fi/en/publications/76a069fc-41ee-40bd-8eb4-a6daa320d65e">Channel Charting Assisted Beam Tracking</a>," IEEE 95th Vehicular Technology Conference: (VTC2022-Spring), June 2022

* P. Q. Viet and D. Romero, "<a href="https://arxiv.org/pdf/2204.10690.pdf">Implicit Channel Charting with Application to UAV-aided Localization</a>," IEEE International Workshop on Signal Processing Advances in Wireless Communications (SPAWC), July 2022 

* F. Euchner, P. Stephan, M. Gauger, S. Dörner, S. ten Brink, "<a href="https://arxiv.org/abs/2206.09774">Improving Triplet-Based Channel Charting on Distributed Massive MIMO Measurements</a>," IEEE International Workshop on Signal Processing Advances in Wireless Communications (SPAWC), July 2022

* T. Yassine, L. Le Magoarou, S. Paquelet, and M. Crussière, "<a href="https://arxiv.org/abs/2204.13996">Leveraging Triplet Loss and Nonlinear Dimensionality Reduction for On-the-Fly Channel Charting</a>," IEEE International Workshop on Signal Processing Advances in Wireless Communications (SPAWC), July 2022

* L. Ribeiro, M. Leinonen, I. Rathnayaka, H. Al-Tous, and M. Juntti, "<a href="https://research.aalto.fi/files/87405522/Al_tous_Multicell.pdf">Channel Charting Aided Pilot Allocation in Multi-Cell Massive MIMO mMTC Networks</a>," IEEE International Workshop on Signal Processing Advances in Wireless Communications (SPAWC), July 2022

* P. Agostini, Z. Utkovski, and S. Stańczak, "Federated Learning for Multipoint Channel Charting," IEEE International Workshop on Signal Processing Advances in Wireless Communications (SPAWC), July 2022, <a href="https://ieeexplore.ieee.org/document/9833960">paywall link</a>

* L. Le Magoarou, T. Yassine, S. Paquelet, and M. Crussière, "<a href="https://arxiv.org/abs/2212.12340">Channel Charting Based Beamforming</a>," 56th Asilomar Conference on Signals, Systems, and Computers, Oct. 2022

* H. Al-Tous, P. Kazemi, C. Studer, and O. Tirkkonen, "<a href="https://acris.aalto.fi/ws/portalfiles/portal/104535746/Asilomar2022_Angle_delay_power_CSI_feature_12_.pdf">Channel Charting with Angle-Delay-Power-Profile Features and Earth-Mover Distance</a>," 56th Asilomar Conference on Signals, Systems, and Computers, Oct. 2022

* Y. Xu, M. Zhao, S. Zhang, and G. He, "Channel Charting-Based Pilot Assignment over Spatially Correlated Channels," International Conference on Wireless Communications and Signal Processing (WCSP), Nov. 2022, <a href="https://ieeexplore.ieee.org/document/10039367">paywall link</a>

* Z. Wang, Y. Xu, M. Zhao, S. Zhang, and G. He, "How Soon Will Channel Charting Be Inapplicable in User Moving Scenarios?: Some Answers," IEEE Global Communications Conference (GLOBECOM), Dec. 2022, <a href="https://ieeexplore.ieee.org/document/10000794">paywall link</a>

* L. Ribeiro, M. Leinonen, H. Al-Tous, O. Tirkkonen, and M. Juntti, "<a href="https://ieeexplore.ieee.org/document/9968109">Channel Charting Aided Pilot Reuse for Massive MIMO Systems With Spatially Correlated Channels</a>," IEEE Open Journal of the Communications Society, Dec. 2022

2023

* A. Aly, E. Ayanoglu, "Estimation of Cellular Wireless User Coordinates via Channel Charting and MUSIC," International Conference on Computing, Networking and Communications (ICNC), Feb. 2023, <a href="https://ieeexplore.ieee.org/document/10074200">paywall link</a>

* M. Stahlke, G. Yammine, T. Feigl, B. W. Eskofier, C. Mutschler, "<a href="https://ieeexplore.ieee.org/abstract/document/10070385">Indoor Localization with Robust Global Channel Charting: A Time-Distance-Based Approach</a>," IEEE Transactions on Machine Learning in Communications and Networking, Mar. 2023; <a href="https://arxiv.org/abs/2210.06294">arXiv preprint</a>, <a href="https://github.com/mutschcr/cc_tmcn">GitHub repository</a>

* A. Aly and E. Ayanoglu, "Channel Charting: Model-Based Approaches," IEEE International Conference on Communications (ICC), May 2023, <a href="https://ieeexplore.ieee.org/document/10279477">paywall link</a>

* P. Ferrand, M. Guillaud, C. Studer, O. Tirkkonen, "<a href="https://arxiv.org/abs/2304.08095">Wireless Channel Charting: Theory, Practice, and Applications</a>," IEEE Communications Magazine, Jun. 2023

* H. Aghajari, M. Naderi Soorki,  S. Ahmadinabi, A. Rezazadeh, S. Ranjbaran, M. Nitti  "<a href="https://research.aalto.fi/en/publications/f724f29e-f72a-48b3-b836-dece2402eda4">Multi-Point Channel Charting for Long Range Wireless Networks: an Experimental Study</a>," IEEE International Mediterranean Conference on Communications and Networking (MeditCom), Sep. 2023

* P. Kazemi, H. Al-Tous, T. Ponnada, C. Studer, and O. Tirkkonen, "<a href="https://research.aalto.fi/en/publications/9a47ccf7-bc77-475f-890f-69227a7c85e2">Beam SNR Prediction Using Channel Charting</a>," IEEE Transactions on Vehicular Technology, Oct. 2023

* T. Yassine, B. Chatelier, V. Corlay, M. Crussière, S. Paquelet, O. Tirkkonen, L. Le Magoarou, "<a href="https://arxiv.org/abs/2312.02239">Model-based Deep Learning for Beam Prediction based on a Channel Chart</a>," Asilomar Conference on Signals, Systems, and Computers, Nov. 2023

* F. Euchner, P. Stephan, S. ten Brink, "<a href="https://arxiv.org/abs/2312.01968">Augmenting Channel Charting with Classical Wireless Source Localization Techniques</a>," Asilomar Conference on Signals, Systems, and Computers, Nov. 2023, <a href="https://github.com/Jeija/ToA-AoA-Augmented-ChannelCharting/">GitHub repository</a>

* S. Taner, M. Guillaud, O. Tirkkonen, C. Studer, "<a href="https://arxiv.org/abs/2312.04514">Channel Charting for Streaming CSI Data</a>," Asilomar Conference on Signals, Systems, and Computers, Nov. 2023

* P. Agostini, Z. Utkovski, I. Bjelakovic, S. Stańczak, "Learning Privacy-Preserving Channel Charts," Asilomar Conference on Signals, Systems, and Computers, Nov. 2023, <a href="https://ieeexplore.ieee.org/document/10476839">paywall link</a>

* P. Agostini, Z. Utkovski, S. Stańczak, "Channel Charting for Beam Management in Sub-THz Systems," Asilomar Conference on Signals, Systems, and Computers, Nov. 2023, <a href="https://ieeexplore.ieee.org/document/10476798">paywall link</a>

* Y. Ye, Z. Chen, M. Zhao, and S. Zhang, "Energy Consumption Constrained Resource Cell Optimization Based on Multipoint Channel Charting," International Conference on Wireless Communications and Signal Processing (WCSP), Nov. 2023, <a href="https://ieeexplore.ieee.org/document/10404263">paywall link</a>

* S. Taner, V. Palhares, C. Studer, "<a href="https://arxiv.org/abs/2308.14498">Channel Charting in Real-World Coordinates</a>," IEEE Global Communications Conference (GLOBECOM), Dec. 2023

* J. Zhang, F. Wu, Y. Yang, and J. Chen, "Beam Tracking: A Channel Charting and Neighborhood Search Based Method," IEEE Global Communications Conference (GLOBECOM), Dec. 2023, <a href="https://ieeexplore.ieee.org/document/10436988">paywall link</a>

2024

* A. Aly and E. Ayanoglu, "<a href="https://arxiv.org/abs/2206.14330">Model-Based Approaches to Channel Charting</a>," IEEE Transactions on Communications, Feb. 2024

* P. Stephan, F. Euchner, S. ten Brink, "<a href="https://arxiv.org/abs/2308.09539">Angle-Delay Profile-Based and Timestamp-Aided Dissimilarity Metrics for Channel Charting</a>," IEEE Transactions on Communications, Apr. 2024

* Z. Uykan, H. Al-Tous, H. Yiğitler, R. Jäntti, and O. Tirkkonen, "<a href="https://acris.aalto.fi/ws/portalfiles/portal/157045308/CC_WCNC2024.pdf">Angle-Delay Features and Distances for Channel Charting</a>," IEEE Wireless Communications and Networking Conference (WCNC), Apr. 2024

* L. Zhao, Y. Yang, Q. Xiong, H. Wang, B. Yu, F. Sun, C. Sun, "<a href="https://arxiv.org/abs/2403.20091">A Signature Based Approach Towards Global Channel Charting with Ultra Low Complexity</a>," IEEE International Conference on Communications Workshops (ICC Workshops), Jun. 2024

* M. Stahlke, G. Yammine, T. Feigl, B. M. Eskofier, C. Mutschler, "<a href="https://arxiv.org/abs/2311.08016">Velocity-Based Channel Charting with Spatial Distribution Map Matching</a>," IEEE Journal of Indoor and Seamless Positioning and Navigation, 2024

* B. Shaikh, P. Garau Burguera, H. Al-Tous, M. Juntti, B. M. Khan, and O. Tirkkonen, "<a href="https://research.aalto.fi/en/publications/7fe48b19-1d98-4c1b-8934-718b16cdc0db">Channel Charting Based Pilot Allocation in MIMO Systems</a>," IEEE 35th International Symposium on Personal, Indoor and Mobile Radio Communications (PIMRC), Sep. 2024

* F. Euchner, P. Stephan, S. ten Brink, "<a href="https://arxiv.org/abs/2404.09620">Leveraging the Doppler Effect for Channel Charting</a>," 25th IEEE International Workshop on Signal Processing Advances in Wireless Communications (SPAWC), Sep. 2024, <a href="https://github.com/Jeija/Doppler-Effect-ChannelCharting/">GitHub repository</a>

* B. Shaikh, P. G. Burguera, H. Al-Tous, M. Juntti, M. Khan, O. Tirkkonen, "<a href="https://research.aalto.fi/en/publications/pilot-assignment-based-on-aoa-information-using-channel-charting-">Pilot Assignment based on AoA Information using Channel Charting in Massive MIMO Systems</a>," 25th IEEE International Workshop on Signal Processing Advances in Wireless Communications (SPAWC), Sep. 2024

* Y. Vindas, M. Guillaud, "<a href="https://hal.science/hal-04685466">Multi-Site Wireless Channel Charting Through Latent Space Alignment</a>," 25th IEEE International Workshop on Signal Processing Advances in Wireless Communications (SPAWC), Sep. 2024

* T. Yassine, L. Le Magoarou, M. Crussière, S. Paquelet, "<a href="https://arxiv.org/abs/2310.03762">Optimizing Multicarrier Multiantenna Systems for LoS Channel Charting</a>," IEEE Transactions on Wireless Communications, Oct. 2024

* F. Euchner, P. Stephan, S. ten Brink, "<a href="https://arxiv.org/abs/2412.01715">Uncertainty-Aware Dimensionality Reduction for Channel Charting with Geodesic Loss</a>," Asilomar Conference on Signals, Systems, and Computers, Oct. 2024, <a href="https://github.com/Jeija/Geodesic-Uncertainty-Loss-ChannelCharting">GitHub repository</a>

* P. G. Burguera, B. Shaikh, H. Al-Tous, O. Tirkkonen, "<a href="https://research.aalto.fi/en/publications/pilot-allocation-for-cell-free-massive-mimo-based-on-channel-char">Pilot Allocation for Cell-Free Massive MIMO based on Channel Charting</a>," Asilomar Conference on Signals, Systems, and Computers, Oct. 2024

* B. Chatelier, V. Corlay, M. Crussière, L. Le Magoarou, "<a href="https://arxiv.org/abs/2501.01431">CSI Compression using Channel Charting</a>," Asilomar Conference on Signals, Systems, and Computers, Oct. 2024

* Y. Jiang and E. Ayanoglu, "<a href="https://arxiv.org/abs/2412.13217">Alternative Channel Charting Techniques in Cellular Wireless Communications</a>," Asilomar Conference on Signals, Systems, and Computers, Oct. 2024

* Y. Ye, C. Xu, Z. Wang, L. Shan, and S. Zhang, "Multi-Point Channel Charting Aided Resource Management in Cell-Free Networks," International Conference on Future Communications and Networks (FCN), Nov. 2024, <a href="https://ieeexplore.ieee.org/document/10985538">paywall link</a>

* O. Esrafilian, M. Ahadi, F. Kaltenberger, D. Gesbert, "<a href="https://arxiv.org/abs/2405.04357">Global Scale Self-Supervised Channel Charting with Sensor Fusion</a>," IEEE Globecom Workshops (GC Wkshps), Dec. 2024

* H. Che, L. You, J. Wang, Z. Jin, C. Xie, X. Gao, "<a href="https://arxiv.org/abs/2412.20920">Channel Charting-assisted Non-orthogonal Pilot Allocation for Uplink XL-MIMO Transmission</a>," arXiv preprint, Dec. 2024

2025

* P. Stephan, F. Euchner, S. ten Brink, "<a href="https://arxiv.org/abs/2410.11486">Channel Charting-Based Channel Prediction on Real-World Distributed Massive MIMO CSI</a>," IEEE Wireless Communications and Networking Conference (WCNC), Mar. 2025, <a href="https://github.com/phillipstephan/ChannelCharting-ChannelPrediction">GitHub repository</a>

* S. Taner, V. Palhares, C. Studer, "<a href="https://arxiv.org/abs/2406.13722">Channel Charting in Real-World Coordinates with Distributed MIMO</a>," IEEE Transactions on Wireless Communications, April 2025

* M. E. M. Makhlouf, M. Guillaud, Y. Vindas, "<a href="https://hal.science/hal-05037063/">Multi-cell Outdoor Channel State Information Dataset (MOCSID)</a>," 2025 EuCNC & 6G Summit, June 2025

* V. Palhares, S. Taner,  and C. Studer, "<a href="https://arxiv.org/abs/2506.05237">CSI2Vec: Towards a Universal CSI Feature Representation for Positioning and Channel Charting</a>," arXiv preprint: 2506.05237, June 2025

* Y. Vindas and M. Guillaud, "<a href="https://hal.science/hal-04765610">Dynamic Channel Charting: Integrating Online Sample Selection with Continual Learning for Streaming CSI Data</a>," IEEE International Conference on Communications (ICC), June 2025

* Y. Wu, Y. Pan, J. Ji, C.-X. Wang, J. Li, and C. Huang, "An Improved Triplet-Based Channel Charting Algorithm for Positioning via Covariance Feature," IEEE International Conference on Communications (ICC), June 2025, <a href="https://ieeexplore.ieee.org/document/11160825">paywall link</a>

* F. Euchner, D. Kellner, P. Stephan, S. ten Brink, "<a href="https://arxiv.org/abs/2504.09924">Passive Channel Charting: Locating Passive Targets using Wi-Fi Channel State Information</a>," IEEE International Workshop on Signal Processing Advances in Wireless Communications (SPAWC), July 2025, <a href="https://github.com/Jeija/ESPARGOS-Passive-ChannelCharting">GitHub repository</a>

* H. Park, Y. Jang, and J.-W. Choi, "Channel Charting-Based Vehicle Position Estimation in Real-World Coordinates of Lanes," International Conference on Ubiquitous and Future Networks (ICUFN), July 2025, <a href="https://ieeexplore.ieee.org/document/11169810">paywall link</a>

* B. Shaikh, P. Garau Burguera, H. Al-Tous, M. Juntti, B. M. Khan, and O. Tirkkonen, "<a href="https://ieeexplore.ieee.org/document/11072106">Pilot Allocation in Multi-Cell MIMO Systems Based on Missing Data Imputation</a>," IEEE Access, 2025

* Ge Chen, P. Chen, and L. Cheng, "<a href="https://arxiv.org/abs/2509.13030">Deep Tensor Learning for Reliable Channel Charting from Incomplete and Noisy Measurements</a>," European Signal Processing Conference (EUSIPCO), Sep. 2025

* R. Poeggel, M. Stahlke, J. Pirkl, J. Ott, G. Yammine, T. Feigl, and C. Mutschler, "<a href="https://arxiv.org/abs/2505.10194">Passive Channel Charting: Locating Passive Targets using a UWB Mesh</a>," International Conference on Indoor Positioning and Indoor Navigation (IPIN), Sep. 2025

* P. Stephan, F. Euchner, S. ten Brink, "<a href="https://arxiv.org/abs/2508.02553">CSI Obfuscation: Single-Antenna Transmitters Can Not Hide from Adversarial Multi-Antenna Radio Localization Systems</a>," 28th International Workshop on Smart Antennas (WSA), Sep. 2025, <a href="https://github.com/phillipstephan/Adversarial-Radio-Localization-under-CSI-Obfuscation">GitHub repository</a>

* K. Sun, J. Yang, C.-K. Wen, and S. Jin, "<a href="https://ieeexplore.ieee.org/document/11172311">Channel Charting for UAV Navigation in RIS-Assisted ISAC Systems</a>," IEEE Journal of Selected Topics in Electromagnetics, Antennas and Propagation, Sep. 2025

* J. Zhang, S. Wang, J. Chen, F. Wu, J. Tao, and Z. Gu, "<a href="https://arxiv.org/abs/2510.08144">Channel Charting based Fast Beam Tracking Design and Implementation</a>," arXiv preprint: 2510.08144, Oct. 2025

* L. Cazzella, F. Linsalata, M. Maleki, D. Badini, M. Matteucci, and U. Spagnolini, "<a href="https://arxiv.org/abs/2508.09055">Chartwin: a Case Study on Channel Charting-aided Localization in Dynamic Digital Network Twins</a>," IEEE 102nd Vehicular Technology Conference (VTC2025-Fall), Oct. 2025

* F. Xu, J. Deng, J. Zhang, and Y. Liu, "Mobile User Trajectory Anomaly Detection via Unsupervised Channel Charting," IEEE Wireless Communications Letters, Oct. 2025, <a href="https://ieeexplore.ieee.org/document/11201239">paywall link</a>

* J. Tang, X. Gao, L. You, X.-G. Xia, and C.-X. Wang, "Massive MIMO-OFDM Statistical CSI Acquisition with Physical Channel Charting," International Conference on Wireless Communications and Signal Processing (WCSP), Oct. 2025, <a href="https://ieeexplore.ieee.org/document/11352315">paywall link</a>

* R. Wiesmayr, F. Zumegen, S. Taner, C. Dick, and C. Studer, "<a href="https://arxiv.org/abs/2512.10809">CSI-Based User Positioning, Channel Charting, and Device Classification with an NVIDIA 5G Testbed</a>," in *Asilomar Conf. Signals, Syst., Comput.*, arXiv preprint:2512.10809, Oct. 2025

* H. Abbass, L. Le Magoarou, J. Farah, and M. Crussière, "<a href="https://cnrs.hal.science/hal-05393026">Channel Charting for Efficient Precoding in Cell-Free Massive MIMO</a>," 59th Asilomar Conference on Signals, Systems, and Computers, Oct. 2025

* M. E. M. Makhlouf, Y. Vindas, A. Kumar, M. Guillaud, and M. Di Renzo, "<a href="https://cnrs.hal.science/hal-05393874v1">Charting Channels in the Presence of RIS</a>," 59th Asilomar Conference on Signals, Systems, and Computers, Oct. 2025

* P. Stephan, F. Euchner, S. ten Brink, "<a href="https://arxiv.org/abs/2512.15399">Three-Dimensional Radio Localization: A Channel Charting-Based Approach</a>," 59th Asilomar Conference on Signals, Systems, and Computers, Oct. 2025, <a href="https://github.com/phillipstephan/3D-ChannelCharting">GitHub repository</a>

* J. Pirkl, J. Ott, M. Stahlke, G. Yammine, T. Feigl, and C. Mutschler, "<a href="https://arxiv.org/abs/2602.04704">Resilient Channel Charting Under Varying Radio Link Availability</a>," 59th Asilomar Conference on Signals, Systems, and Computers, Oct. 2025

* T. Xu, L. You, J. Wang, C. Xie, H. Che, C. Sun, and X. Gao, "Efficient Base Station Handover via Multipoint Channel Charting-Based SNR Prediction," IEEE Communications Letters, Nov. 2025, <a href="https://ieeexplore.ieee.org/document/11223663">paywall link</a>

2026

* Y. Gao, W. Xie, Y. Liu, B. Hu, J. Du, and S. Xu, "<a href="https://arxiv.org/abs/2601.18473">Dynamic Channel Charting: An LSTM-AE-based Approach</a>," arXiv preprint: 2601.18473 (in Chinese), Jan. 2026

* C.-H. Lee, H. Choi, Y. Arakawa, and J.-D. Kim, "Cross-Domain Passive Channel Charting from Wi-Fi Sensing toward Robust Indoor Positioning," IEEE International Conference on Pervasive Computing and Communications Workshops (PerCom Workshops), Mar. 2026, <a href="https://ieeexplore.ieee.org/document/11585421">paywall link</a>

* M. Maleki, R. Aghazadeh Ayoubi, M. Mizmizi, and U. Spagnolini, "<a href="https://arxiv.org/abs/2508.07305">Channel Charting in Smart Radio Environments</a>," IEEE Wireless Communications and Networking Conference (WCNC), Apr. 2026

* M. Ahadi, O. Esrafilian, F. Kaltenberger, and A. Malik, "<a href="https://arxiv.org/abs/2510.08001">TDoA-Based Self-Supervised Channel Charting with NLoS Mitigation</a>," IEEE Transactions on Machine Learning in Communications and Networking, Apr. 2026

* A. Kumar, Y. Vindas, and M. Guillaud, "<a href="https://hal.science/hal-05395262v1">Doppler-Supervised Channel Charting</a>," IEEE International Conference on Communications (ICC), May 2026

* S. Sawadogo, L. Le Magoarou, V. Savaux, M. Crussière, P. Savelli, and P. Castel, "<a href="https://doi.org/10.36227/techrxiv.176964113.38109627/v1">Channel Charting for Secure Massive MIMO Communications With Flexible Exclusion Area</a>," IEEE International Conference on Communications (ICC), May 2026

* A. Garg, R. Shukla, S. Srivastava, and A. K. Jagannatham, "<a href="https://arxiv.org/abs/2606.06640">SEMIKHORN: Globally Balanced Affinities for mmWave Localization in MU mMIMO Systems</a>," IEEE International Conference on Communications (ICC), May 2026

* M. Gu, K. Zhao, and Z. Zheng, "<a href="https://doi.org/10.1016/j.dcan.2026.05.006">Model-Assisted Channel Charting for 5G-Advanced Localization with Sparse Data</a>," Digital Communications and Networks, 2026

* T. Xu, L. You, J. Wang, C. Xie, C. Sun, and X. Gao, "Leveraging Channel Charting for Localization With Weakly Supervised Learning," IEEE Wireless Communications Letters, 2026, <a href="https://ieeexplore.ieee.org/document/11626941">paywall link</a>

* A. Piroddi, T. Kanakis, and M. O. Agyeman, "<a href="https://ieeexplore.ieee.org/document/11653232">WARDEN: Wiener-Adaptive Residual Dynamic ENcoder for Channel Charting in Future Cellular Networks</a>," IEEE Access, 2026

* Y. Pan, J. Li, Y. Wu, J. Ji, C. Huang, and C.-X. Wang, "A Channel Charting-Based Semi-Supervised Positioning Algorithm With Co-Training," IEEE Transactions on Communications, 2026, <a href="https://ieeexplore.ieee.org/document/11517459">paywall link</a>

* J. Tang, X. Gao, L. You, X.-G. Xia, and C.-X. Wang, "<a href="https://arxiv.org/abs/2606.19010">Channel Charting With Physical Channel Fingerprints for Massive MIMO-OFDM Channel Acquisition</a>," IEEE Transactions on Wireless Communications, 2026

* N. Saba, P. Garau Burguera, J. Liao, H. Al-Tous, O. Tirkkonen, and R. Jäntti, "<a href="https://research.aalto.fi/en/publications/backscatter-devices-assisted-channel-charting/">Backscatter Devices Assisted Channel Charting</a>," IEEE Vehicular Technology Conference (VTC), Jun. 2026

* J. Zhu, J. Jiao, Y. Ma, R. Deng, X. Wang, P. Liu, and Y. Li, "Robust Channel Charting for Large-Scale Indoor Localization: A Weakly Supervised Framework with Sparse Anchors," IEEE 103rd Vehicular Technology Conference (VTC2026-Spring), June 2026, <a href="https://ieeexplore.ieee.org/document/11757673">paywall link</a>

* P. Garau Burguera, H. Al-Tous, and O. Tirkkonen, "Distributed Multi-point Channel Charting for Cell-Free Massive MIMO Systems," IEEE 103rd Vehicular Technology Conference (VTC2026-Spring), June 2026, <a href="https://ieeexplore.ieee.org/document/11757268">paywall link</a>

* H. Park, P. Garau Burguera, and H. Al-Tous, "Lightweight Channel Chart Informed Transformer for Localization," IEEE 103rd Vehicular Technology Conference (VTC2026-Spring), June 2026, <a href="https://ieeexplore.ieee.org/document/11757345">paywall link</a>

* Y. Wang, L. You, H. Zhou, W. Wang, K.-X. Li, X.-G. Xia, and X. Gao, "Massive MIMO LEO Satellite Communications with FIMCC-Aided Pilot Reuse," IEEE 103rd Vehicular Technology Conference (VTC2026-Spring), June 2026, <a href="https://ieeexplore.ieee.org/document/11756706">paywall link</a>

* A. K. A. Passah, R. C. de Lamare, and A. Chorti, "<a href="https://arxiv.org/abs/2606.03571">Channel Chart Location Privacy Based on Geo-Indistinguishability</a>," arXiv preprint: 2606.03571, June 2026

* D. Richner, R. Wiesmayr, F. Zumegen, and C. Studer, "<a href="https://arxiv.org/abs/2606.18151">Channel Charting for Position and Orientation</a>," arXiv preprint: 2606.18151, June 2026

* E. Grimaldi, L. Di Nino, M. E. Pandolfo, G. D'Acunto, S. Barbarossa, and P. Di Lorenzo, "<a href="https://arxiv.org/abs/2607.03480">A Sheaf-Theoretic Framework for Distributed Multi-Site Channel Charting</a>," arXiv preprint: 2607.03480, July 2026

* D. Delabie, L. Van der Perre, and L. De Strycker, "Label-Efficient Self-Supervised Acoustic Indoor Positioning Enabling Effortless Deployment," International Symposium on Communication Systems, Networks and Digital Signal Processing (CSNDSP), July 2026, <a href="https://ieeexplore.ieee.org/document/11654381">paywall link</a>

* B. Shi, R. Li, and M. Li, "<a href="https://arxiv.org/abs/2608.21838">PACC: Propagation-Aware Channel Charting with Physics-Guided Metric Learning</a>," arXiv preprint: 2608.21838, Aug. 2026

* H. Abbass, L. Le Magoarou, J. Farah, and M. Crussière, "<a href="https://hal.science/hal-05725391">Channel Charting for Resource Allocation in Cell-Free Massive MIMO</a>," European Signal Processing Conference (EUSIPCO), Sep. 2026

* J. Chen, X. Chu, A. Li, M. Ruan, and Z. Yin, "AGGC: Anchor-Guided Geodesic Charting for Few-Label CSI Indoor Localization," IEEE 37th International Symposium on Personal, Indoor and Mobile Radio Communications (PIMRC), Sep. 2026, <a href="https://ieeexplore.ieee.org/document/11711731">paywall link</a>

* Y. Jin, Y. Zhao, D. Hao, and G. Fodor, "<a href="https://arxiv.org/abs/2609.06204">Rethinking Channel Charting: A Graph Perspective</a>," IEEE Conference on Standards for Communications and Networking (CSCN), Sep. 2026

* H. Che, L. You, J. Wang, Z. Jin, C. Xie, and X. Gao, "<a href="https://ieeexplore.ieee.org/document/11739686">Channel Charting-Assisted Pilot Reuse for Uplink Extremely Large-Scale Multiple-Input Multiple-Output Transmission</a>," Chinese Journal of Electronics, Sep. 2026

* J. M. Mateos-Ramos, F. Zumegen, H. Wymeersch, C. Häger, and C. Studer, "<a href="https://arxiv.org/abs/2511.09227">Positioning via Digital-Twin-Aided Channel Charting with Large-Scale CSI Features</a>," IEEE Transactions on Wireless Communications, 2026

* M. Maleki, R. Aghazadeh Ayoubi, M. Mizmizi, and U. Spagnolini, "<a href="https://arxiv.org/abs/2511.00919">Toward Channel Charting Enhancement With Electromagnetic Surfaces: From Static Design to Reconfigurable Operation</a>," IEEE Transactions on Communications, 2026

* Y. Wang, L. You, H. Zhou, W. Wang, K.-X. Li, X.-G. Xia, and X. Gao, "FIMCC-Aided Pilot Assignment for Massive MIMO LEO Satellite Communications," IEEE Transactions on Communications, 2026, <a href="https://ieeexplore.ieee.org/document/11744431">paywall link</a>

* M. Sharghi Foroushani, J. Pirkl, J. Ott, M. Stahlke, G. Yammine, T. Feigl, and C. Mutschler, "<a href="https://arxiv.org/abs/2610.25199">ChronoChart: Setup-Agnostic Channel Charting for Label-Free Indoor Localization</a>," International Conference on Indoor Positioning and Indoor Navigation (IPIN), Oct. 2026

* Y. Kafa, L. Le Magoarou, J. Farah, and M. Crussière, "<a href="https://arxiv.org/abs/2611.16996">Channel-Chart-Driven Antenna Activation for Energy-Efficient Cell-Free Massive MIMO</a>," International Conference on Wireless and Mobile Computing, Networking and Communications (WiMob), Oct. 2026

* J. Jiao, G. Wang, R. Deng, Y. Huang, X. Wang, J. Zhu, and Y. Ma, "Deep Manifold Learning for 5G Positioning: Fusing Spatiotemporal Features via Channel Charting," IEEE Transactions on Consumer Electronics, Nov. 2026, <a href="https://ieeexplore.ieee.org/document/11550177">paywall link</a>

* Y. Zhang, G. Pan, M. F. Keskin, O. Kaltiokallio, M. Valkama, and H. Wymeersch, “<a href="https://arxiv.org/abs/2510.27394">UNILocPro: Unified Localization Integrating Model-Based Geometry and Channel Charting</a>,” IEEE Transactions on Wireless Communications, 2026

* Y. Zhang, G. Pan, M. F. Keskin, C. D'Andrea, S. Buzzi, and H. Wymeersch, "<a href="https://arxiv.org/abs/2610.12178">Localization in Multi-Panel Massive MIMO With Clock Asynchronism: A Unified Approach</a>," IEEE Globecom Workshops (GC Wkshps), Dec. 2026

* F. Zumegen, F. Özdemir, O. Tirkkonen, and C. Studer, "<a href="https://arxiv.org/abs/2612.03925">Wi-Fi-Based Positioning: A Channel Charting App</a>," arXiv preprint: 2612.03925, Dec. 2026

## Theses

* P. G. Burguera, "<a href="https://aaltodoc.aalto.fi/bitstream/handle/123456789/97603/master_Garau_Burguera_Pere_2020.pdf?sequence=1">Logical Radio Maps for User Localization in a Real Outdoor Radio Environment</a>," M.S. Thesis report, Aalto University, Finland, Nov. 2020

* M. Stahlke, "<a href="https://open.fau.de/items/7ba05679-4884-4cb5-ad3a-1eb926742d2b">Channel Charting assisted Radio Localization: Towards Reliability and Robustness</a>," doctoral thesis, Jan. 2025

* P. Kazemi, "<a href="https://aaltodoc.aalto.fi/items/c6aaacbc-429f-4224-aa6f-4736dcdf5ad1">Channel Charting-based Radio Resource Management</a>," doctoral thesis, Mar. 2025

* Y. Jiang, "<a href="https://escholarship.org/uc/item/8x65f0v8">A Comparative Analysis of Channel Charting Techniques in Cellular Wireless Communication</a>," M.S. thesis, University of California, Irvine, 2025

* Z. Shu, "<a href="https://escholarship.org/uc/item/1vd587gg">Channel Charting in Wireless Communications: A Comparative Study of Algorithms for Spatial Mapping Using Channel State Information</a>," thesis, University of California, Irvine, 2025

* V. Jordansson, P. Corsénsus, I. Nilsson, and M. Monastyrski, "<a href="https://hdl.handle.net/20.500.12380/311165">AI for Improved Indoor Positioning via Multi-Band Channel Charting</a>," B.Sc. thesis, Chalmers University of Technology, Sweden, 2026

* S. Hultén, "<a href="https://lup.lub.lu.se/student-papers/record/9223523">Wireless Indoor Positioning Using Channel Charting: A Comparison of Deep and Graph Neural Networks</a>," student thesis, Lund University, Sweden, 2026

## Tutorials

* P. Stephan, "<a href="https://dichasus.inue.uni-stuttgart.de/tutorials/tutorial/channelcharting/">Timestamp / Triplet-Based Channel Charting</a>," Online Tutorial, Jul. 2022

* F. Euchner, C. Eun Lee, and P. Stephan "<a href="https://dichasus.inue.uni-stuttgart.de/tutorials/tutorial/dissimilarity-metric-channelcharting/">Dissimilarity Metric-Based Channel Charting</a>," Online Tutorial, Oct. 2023

* M. Guillaud and C. Studer, "<a href="https://github.com/channelcharting/channelcharting.github.io/blob/main/pdf/25ICMLCN_CC_tutorial.pdf">Wireless Channel Charting for Next-Generation Radio Access Networks</a>," IEEE International Conference on Machine Learning for Communication and Networking (ICMLCN), May 2025

* M. Guillaud, "<a href="https://www.comsoc.org/education-training/media-center/advances-wireless-channel-charting">Advances in Wireless Channel Charting</a>," IEEE ComSoc Media Center, Oct. 2026

## Software

* C. Studer, E. Gonultas, and S. Medjkouh, "<a href="https://github.com/IIP-Group/ChannelCharting">Simple Channel Charting MATLAB Simulator</a>," MATLAB code including datasets 

* M. Stahlke, G. Yammine, T. Feigl, B. W. Eskofier, C. Mutschler, <a href="https://github.com/mutschcr/cc_tmcn">Source code for "Indoor Localization with Robust Global Channel Charting"</a>

* P. Stephan, "<a href="https://dichasus.inue.uni-stuttgart.de/tutorials/tutorial/channelcharting/">Timestamp / Triplet-Based Channel Charting</a>," Jupyter Notebook, Tutorial with code

* F. Euchner, C. Eun Lee and P. Stephan, "<a href="https://dichasus.inue.uni-stuttgart.de/tutorials/tutorial/dissimilarity-metric-channelcharting/">Dissimilarity Metric-Based Channel Charting</a>," Jupyter Notebook, Tutorial with code

* F. Euchner, "<a href="https://github.com/Jeija/ToA-AoA-Augmented-ChannelCharting/">Time of Arrival / Angle of Arrival-augmented Channel Charting</a>," Jupyter Notebooks

* F. Euchner, S. ten Brink, "<a href="https://github.com/Jeija/ESPARGOS-WiFi-ChannelCharting/">Channel Charting with WiFi CSI Datasets generated by ESPARGOS</a>," Jupyter Notebooks

* F. Euchner, "<a href="https://github.com/Jeija/ESPARGOS-Passive-ChannelCharting">Passive Channel Charting</a>," Jupyter Notebooks

* P. Stephan, "<a href="https://github.com/phillipstephan/ChannelCharting-ChannelPrediction">Channel Charting-Based Channel Prediction</a>," Jupyter Notebooks

* P. Stephan, "<a href="https://github.com/phillipstephan/Adversarial-Radio-Localization-under-CSI-Obfuscation">Adversarial Radio Localization / Channel Charting</a>," Jupyter Notebooks

* P. Stephan, "<a href="https://github.com/phillipstephan/3D-ChannelCharting">3D Channel Charting</a>," Jupyter Notebooks

* S. Taner, "<a href="https://github.com/IIP-Group/ChannelCharting_StreamingCSI">Channel Charting for Streaming CSI</a>," GitHub repository with PyTorch code for the results in the Asilomar 2023 paper on "<a href="https://arxiv.org/abs/2312.04514">Channel Charting for Streaming CSI Data</a>,"by S. Taner, M. Guillaud, O. Tirkkonen, and C. Studer

* S. Taner, "<a href="https://github.com/IIP-Group/ChannelCharting_RealWorld">Channel Charting in Real-World Coordinates with Distributed MIMO</a>," GitHub repository with PyTorch code for the results in the IEEE Transactions on Wireless Communications 2025 paper on "<a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10969545">Channel Charting in Real-World Coordinates with Distributed MIMO</a>," by S. Taner, V. Palhares, and C. Studer

## CSI Datasets

Below is a compilation of links to some real-world measurement datasets that contain CSI data.
These datasets have previously been used to showcase Channel Charting:

* <a href="https://caez.ethz.ch/">CSI Acquisition at ETH Zurich (CAEZ):</a> CSI from a 5G and a Wi-Fi testbed measured at ETH Zurich in various indoor and outdoor scenarios, includes "ground truth" positions and wideband OFDM-domain CSI from multiple distributed 5G radio units and Wi-Fi access points.

* <a href="https://www.iis.fraunhofer.de/en/ff/lv/dataanalytics/pos/fingerprinting-dataset-for-positioning.html">Fraunhofer UWB and 5G datasets</a>: Measured in an indoor environment, includes channel impulse responses and time of flight / time difference of arrival data, includes "ground truth" positions.

* <a href="https://arxiv.org/abs/2610.25201">Fraunhofer RAIL-5G dataset</a>: 5G NR channel impulse responses recorded in an operational railway maintenance facility with eight distributed radio units and robot-mounted UEs, includes "ground truth" positions; see J. Pirkl, A. Eidloth, M. Kasparek, T. Feigl, and C. Mutschler, "RAIL-5G: A Challenging Real-World Dataset and Benchmark for AI-Based 5G Indoor Localization," IPIN, Oct. 2026.

* <a href="https://dichasus.inue.uni-stuttgart.de">University of Stuttgart DICHASUS dataset collection</a>: CSI data from a distributed massive MIMO-OFDM channel sounder, with time and phase synchronization, includes "ground truth" positions. Various environments and frequencies (indoor / outdoor / industrial).

* <a href="https://espargos.net/datasets/">University of Stuttgart ESPARGOS dataset collection</a>: CSI data from a WiFi-based MIMO-OFDM channel sounder, with phase synchronization, includes "ground truth" positions.

* <a href="https://hal.science/hal-05037063/">Multi-cell Outdoor Channel State Information Dataset (MOCSID)</a>: Outdoor multi-cell CSI dataset; see M. E. M. Makhlouf, M. Guillaud, and Y. Vindas, EuCNC & 6G Summit, June 2025.

## Patents

* C. Studer and O. Tirkkonen, "<a href="https://patents.google.com/patent/US10911168B2/en">Channel Charting in Wireless Systems</a>," U.S. Patent No. 10911168, Feb. 2021

* * *

## Contact

This website is maintained by the <a href="https://iip.ethz.ch/">Integrated Information Processing (IIP) Group</a>, led by <a href="mailto:studer@ethz.ch?subject=Channel Charting Repository">Prof. Christoph Studer</a>, in the <a href="https://ee.ethz.ch/">Department of Information Technology and Electrical Engineering</a> at <a href="https://ethz.ch/en.html">ETH Zürich</a>, Switzerland. 

### Suggest a Resource

In case you would like to suggest a publication, patent, dataset, or software link, then please contact  <a href="mailto:studer@ethz.ch?subject=New Channel Charting Resource">Christoph Studer</a> and provide all the necessary details required to create an item in the above lists. Please note that we prefer open-access resources and discourage the use of papers behind a paywall. 

Website last updated by Christoph Studer using Claude Opus 5.5 on December 7, 2026.

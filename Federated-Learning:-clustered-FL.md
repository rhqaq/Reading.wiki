### {23_MM_FedCE_Cai_BJTU} 
Luxin Cai, Naiyue Chen, Yuanzhouhan Cao, Jiahuan He, and Yidong Li. 2023. FedCE: Personalized Federated Learning Method based on Clustering Ensembles. In Proceedings of the 31st ACM International Conference on Multimedia (MM '23). 

*(_Introduction:_)* FL has Non-IID problems. The current methods lack fine-grained model adjustment ability and require a fixed number of clusters to be associated with clients, which may lead to biased evaluations of similarity for clients with complex data distributions.

*(_Problem Defination:_)* Considering a more complex and realistic scenario that each client contains data that has different number of distributions. For example: Client A has distribution $p_1$ and $p_2$, Client B has distribution $p_3$, $p_4$ and $p_5$.

*(_Method:_)*
<img width="1222" alt="image" src="https://github.com/rhqaq/Reading/assets/52590073/63991acc-f977-49a2-b7b3-54ced4cb3c39">
**a. Feature extraction of mixture distributions(main contribution):**
1)Initial $M$ cluster models and broadcast to $N$ clients. Calculating the losses of all cluster models for clients and get the $MXN$ matrix
<img width="582" alt="image" src="https://github.com/rhqaq/Reading/assets/52590073/7f546422-5a0d-4f6e-a5a1-f9f030478a1d">

and use the historical changeable loss matrix as the **distributions feature** and called the idea of client-cluster interaction as **clustering ensemble**.
It consider the minimal cluster model loss to decide the main cluster type.
<img width="212" alt="image" src="https://github.com/rhqaq/Reading/assets/52590073/bb225601-6cc1-485d-a9e7-51b43aed9899">
 

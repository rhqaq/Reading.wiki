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
It considers the minimal cluster model loss to decide the main cluster type.
<img width="212" alt="image" src="https://github.com/rhqaq/Reading/assets/52590073/bb225601-6cc1-485d-a9e7-51b43aed9899">

Interestingly, it use the several bath losses to calculate the similarity between the main type and other types.
<img width="580" alt="image" src="https://github.com/rhqaq/Reading/assets/52590073/9e17413c-af89-4af5-b4f9-188afe56815d">

Then calculate the historical association values (to avoid initial bias)
<img width="588" alt="image" src="https://github.com/rhqaq/Reading/assets/52590073/eea6f29b-96eb-48ed-bba2-ab690d3cf376">

to get the importance score.  
<img width="576" alt="image" src="https://github.com/rhqaq/Reading/assets/52590073/b447b8fe-cb9d-4bd7-873e-86617aac9ce2">

To determine the the number of distributions in clients, the paper calculates a metric for all cluster type to the main type and the type with small metric is one of the types in the client data.
<img width="583" alt="image" src="https://github.com/rhqaq/Reading/assets/52590073/17a00595-ba66-4e1e-a9ad-c7c66c852359">

In each round, the client local model is initial by:
<img width="579" alt="image" src="https://github.com/rhqaq/Reading/assets/52590073/bae4ef10-cefd-4c4d-aa11-9144d2796716">

and is trained by the loss functions:

<img width="587" alt="image" src="https://github.com/rhqaq/Reading/assets/52590073/b9634c18-14c0-44aa-9719-205859b64a87">

*(_Experiments:_)* Create three scenarios datasets by rotation or uppercase and lowercase.

*(_Conclusion:_)* 
Strengths：1）using the losses of each batch to make the feature of distribution. 2) using the similarity between the losses to decide the number of distributions in each client.
Weaknesses: 1) experiments'dataset only contain three distributions. 2)assuming the distributions in one client should be same. 3)Although it can decide the number of distribution, the method still need to assume the all number distribution in all clients as a constant， which is limitated for continue learning. 



 

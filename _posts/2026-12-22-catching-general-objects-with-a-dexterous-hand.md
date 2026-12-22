---
layout: post
usemathjax: true
tags: [all-posts]
title: "Catching General Objects with a Dexterous Hand"
excerpt: "I am interested in robotics for two reasons. First, the pure amusement of watching robots and second, the large-scale real-world applications that they make possible. For instance: cleaning entire cities, drone deliveries, and practicing sports against humanoid robots."
---

## 1 Introduction

I am interested in robotics for two reasons. First, the pure amusement of watching robots and second, the large-scale real-world applications that they make possible. For instance: cleaning entire cities, drone deliveries, and practicing sports against humanoid robots.

A particularly interesting robotic task is dynamic object catching. One of the reasons this is interesting is there is a time constraint imposed by gravity as well as incoming objects that force the robot to have to work fast, unlike manipulation tasks where speed would be good but not critical for the success of the task. 

Here, I review a paper that addresses this problem: *Catch It All!: Generalizable Dynamic Catching with a Dexterous Hand* by Arth Shukla et al. in 2026 [\[1\]](#ref-shukla2026catchitall) and discuss limitations and potential future work. In this context, I make connections with the paper *EigenDEXplore: Structured Exploration for Dexterous Manipulation with Human Priors* (2026) [\[2\]](#ref-gupta2026eigendexplore), as well as *RMA: Rapid Motor Adaptation for Legged Robots* (2021) [\[3\]](#ref-kumar2021rma), and how techniques from these papers may be used to improve *Catch It All!*.

## 2 Catch It All!

### 2.1 Task and Results

The *Catch It All!* task is as follows. As shown in [Figure 2](#fig:catch-it-all-overview), a seated humanoid robot equipped with a stereo camera and a dexterous hand is tasked with catching a variety of objects thrown towards it.  The robot policy receives as input:

1. a sequence of egocentric images of the past 50 time steps from the camera, which after segmentation with SAM2-Tiny [\[4\]](#ref-ravi2024sam2) and depth information produces a sequence of $$50$$ noisy 3D object position estimates
2. the object dimensions
3. a 10-time-step history of the robot's states and actions.

The policy outputs the final joint angles for the hand and the six-degree-of-freedom wrist position, from which the rest of the arm joint angles can be computed via inverse kinematics. In real-world experiments, the final policy learned in the paper demonstrates a 38.9% success rate for underhand catches and 36.1% success rate for overhand catches, when averaged across plush, deformable, and rigid-elastic objects, as shown in [Table 2](#tab:catch-it-all-real-world).

The specific hardware on which the policy is deployed:

1. Humanoid: Unitree G1 EDU
2. Camera: Zed2i stereo camera
3. Hand: House of Dextra dexterous hand [\[5\]](#ref-fay2026houseofdextra)

<figure markdown="1" id="fig:house-of-dextra" style="text-align:center; margin:1.5em 0;">

<img src="/assets/catching-general-objects/house-of-dextra-hand.png" alt="House of Dextra five-finger variant. Source: House of Dextra Build Guide." style="width:32%; height:auto;">

<figcaption markdown="span">**Figure 1:** House of Dextra five-finger variant. Source: [House of Dextra Build Guide](https://an-axolotl.github.io/HouseofDextra/build_guide).</figcaption>

</figure>

<figure markdown="1" id="fig:catch-it-all-overview" style="text-align:center; margin:1.5em 0;">

<img src="/assets/catching-general-objects/catch-it-all-overview.png" alt="Overview from Catch It All (Shukla et al., 2026)." style="width:100%; height:auto;">

<figcaption markdown="span">**Figure 2:** Overview from Catch It All (Shukla et al., 2026).</figcaption>

</figure>

<figure markdown="1" id="tab:catch-it-all-evaluations" style="text-align:center; margin:1.5em 0;">

<figcaption markdown="span">**Table 1:** Sim and sim-to-sim evaluations. Success rate (%) of all policy types, 95% CIs. Highest success rate per column is bolded; second-highest is underlined; our method is highlighted blue. From Catch It All (Shukla et al., 2026).</figcaption>

<img src="/assets/catching-general-objects/catch-it-all-table1.png" alt="Sim and sim-to-sim evaluations. Success rate (%) of all policy types, 95% CIs. Highest success rate per column is bolded; second-highest is underlined; our method is highlighted blue. From Catch It All (Shukla et al., 2026)." style="width:80%; height:auto;">

</figure>

<figure markdown="1" id="tab:catch-it-all-real-world" style="text-align:center; margin:1.5em 0;">

<figcaption markdown="span">**Table 2:** Real-world evaluations. Underhand and overhand catch success rate (%). From Table III of Catch It All (Shukla et al., 2026).</figcaption>

<img src="/assets/catching-general-objects/catch-it-all-table3.png" alt="Real-world evaluations. Underhand and overhand catch success rate (%). From Table III of Catch It All (Shukla et al., 2026)." style="width:65%; height:auto;">

</figure>

### 2.2 Method

#### 2.2.1 Pure Reinforcement Learning Baseline with Noisy Object Position

The first attempt to solve this problem is to directly train a policy via reinforcement learning using as the state the three sets of inputs mentioned previously ((1) a sequence of noisy position estimates, (2) the object dimensions, and (3) a 10-time-step history of the robot's states and actions). The rewards for training the policy are described in detail in the paper, including a special “grasping” reward. Here we observe that such a policy performs very poorly. The results of this policy are shown in the fourth row of [Table 1](#tab:catch-it-all-evaluations), labelled “RL Only, Real Obs”. The first set of columns are the success rates in simulation for underhand and overhand catches, which are around $$2.2\%$$ and $$5.8\%$$ respectively, while the last two columns are the sim-to-sim transfer success rates, which are close to $$0\%$$. 

However, from the paper, one aspect is unclear about how point $$(1)$$ of the input is given to this pure RL baseline, since the evaluation is completely in simulation. One option is to imitate exactly what happens in real: produce the sequence of noisy position estimates from camera observations, via segmentation and depth information. Another option is that noise is added to the ground truth position of the object which is available in simulation and given as input to the policy as an approximation of the position estimate that would have been made in the real-world setting. In any case, the policy receives some noisy position estimate, and clearly does badly. However, if the row in the table is produced by the latter method of giving a noisy position estimate to the policy, it is unclear if this noisy position estimate would follow the same distribution as the real-world setting. 

#### 2.2.2 Pure Reinforcement Learning Baseline with Ground Truth Object Position

Next, an RL policy is trained with the ground truth object position provided as input, instead of a noisy estimate which is available in simulation. The success rates for this policy are provided in the third row of [Table 1](#tab:catch-it-all-evaluations), labelled “RL G.T. Obs (ours, teacher)”. The success rates are remarkably high when compared to the noisy input case, with underhand and overhand catches in simulation reaching around $$79.5\%$$ and $$60.0\%$$ respectively, and sim-to-sim transfer success rates for underhand being $$81.6 \%$$ and overhand being around $$22.1 \%$$. (The overhand sim-to-sim rates, while better than the baseline RL with noisy inputs are still quite low). This motivates a teacher-student training method where this ground-truth RL policy (shown in Stage 1 of [Figure 3](#fig:catch-it-all-method)) is the teacher used to train a student policy. 

#### 2.2.3 Final Student Policy

The student policy, shown in Stage 2 of [Figure 3](#fig:catch-it-all-method), is trained to imitate the teacher policy while receiving noisy object position estimates as input using the DAgger method [\[6\]](#ref-ross2011dagger). The success rates from the teacher transfer with some degradation. As shown in the last row of [Table 1](#tab:catch-it-all-evaluations), labelled “DAgger Real Obs”, the student policy achieves around $$54.4\%$$ and $$49.4 \%$$ success rates in simulation for underhand and overhand catches respectively, and sim-to-sim transfer success rates of around $$56.3\%$$ and $$37.0\%$$ for underhand and overhand catches respectively. This same policy is then deployed on hardware to achieve the final underhand and overhand success rates $$38.9 \%$$ and $$36.1 \%$$ in real.  

### 2.3 Limitations and Future Work

This work is an excellent first step towards humanoid catching dynamic objects, but both has several limitations and inspires various extensions for future work. 

1. Can the success rate achieved by this policy be achieved by a much simpler baseline? For instance, particularly with the House of Dextra hand ([Figure 1](#fig:house-of-dextra)) that has relatively symmetric fingers, it is natural to ask whether a simple clawing motion would always catch objects thrown towards it, without the need for a finger policy. Thus, one may design a policy that need only predict the 6 degrees of freedom for the wrist position, a variable for when to claw, and a variable for how much to claw. This policy would only output $$8$$ values rather than the current $$26$$ ($$20$$ for hand DOFs and $$6$$ for wrist DOFs). It may be simpler to train a policy in this low-dimensional space, and would be good to verify whether such a policy would also achieve the $$\approx 40\%$$ success rate for catching achieved in real by *Catch It All!*. Moreover a limitation already mentioned in the paper is that success rates even in sim drop by $$20 \%$$ for long-axis objects, making it even more pertinent to ask whether an always-clawing policy achieves the paper's results. If such an always-clawing policy does work to achieve the paper's results, then what are the cases where it would fail? It would then be important to test whether a new policy succeeds in those cases.

2. A stand-out feature of all the videos of the experiment in real (<https://arth-shukla.github.io/catch-it-all/>) is that all the objects are thrown quite close to the robot hand if not directly at it. What would change if the objects were thrown further away? Does the policy fail, and if so, why?

3. The extensions to this work are only limited by one's imagination. An obvious extension is objects being thrown at greater distances, a more diverse set of objects, or the humanoid catching objects while standing—this final scenario already mentioned as future work by the authors. One can also envision situations where the humanoid needs to run to catch objects (for instance, an ultimate frisbee type scenario would be particularly interesting both for testing humanoid dynamics and dexterous grip), juggling diverse objects, etc.

<figure markdown="1" id="fig:catch-it-all-method" style="text-align:center; margin:1.5em 0;">

<img src="/assets/catching-general-objects/catch-it-all-method.png" alt="Teacher-student training. From Figure 2 of Catch It All (Shukla et al., 2026)." style="width:100%; height:auto;">

<figcaption markdown="span">**Figure 3:** Teacher-student training. From Figure 2 of Catch It All (Shukla et al., 2026).</figcaption>

</figure>

## 3 EigenDEXplore

The paper *EigenDEXplore* by Gupta et al. (2026) [\[2\]](#ref-gupta2026eigendexplore) introduces a task-agnostic technique to improve any reinforcement learning pipeline for dexterous manipulation. 

To understand how it works, let us look at a typical RL pipeline that may be used for dexterous tasks. Consider PPO, where an actor neural network initially predicts a mean action $$A_t = \mu_\theta(s_t) \in \mathbb R^d$$ where $$d$$ is the number of joint angles in the robotic hand and $$s_t$$ is the state at time-step $$t$$.  This mean action is then used to collect several trajectories: that is sequences of the form $$\textit{state } (s_1), \textit{action } (a_1), \textit{reward } (r_1), \textit{state } (s_2), \textit{action } (a_2), \textit{reward } (r_2)...$$ . The rewards depend on the particular dexterous manipulation task one wishes to accomplish. The action at time $$t$$ is sampled as $$a_t \sim \mathcal{N}(A_t, \mathrm{diag}(\sigma_1^2, \ldots, \sigma_d^2))$$, a Gaussian with mean $$A = \mu_\theta(s_t)$$ and diagonal covariance matrix. That is, each element $$a_{t,i}$$ is sampled independently from a Gaussian with mean $$A_i$$ and variance $$\sigma_i^2$$. These explored trajectories, combined with a critic neural network are used to improve the actor network that then outputs a mean action $$A$$ for the next iteration that gives a better reward. 

The idea of *EigenDEXplore* is that the samples to generate trajectories need not come from an independent Gaussian distribution for each joint. Indeed, in most human tasks, the way we move our joints is quite correlated. Thus, the hypothesis is that the reinforcement learning may learn better policies by sampling from a correlated Gaussian instead. 

How is this correlated distribution prepared? First several frames of typical human hand poses are obtained from a large video dataset of humans performing everyday tasks (EgoSuite-Open100K) [\[7\]](#ref-lightwheel2026egosuite). The hand poses in these frames are retargeted to robot hands using the kinematic retargeting procedure of Li et al. (2025), *ManipTrans* [\[8\]](#ref-li2025maniptrans). PCA is performed on this dataset to obtain the top $$k$$ principal components that capture typical human hand movements. Then, in addition to the joint-noise (independent Gaussians for each joint), an additional correlation noise is added, which is independent Gaussians along these $$k$$ components. The result is that each action $$a_t$$ required to generate the trajectories is now sampled from $$\mathcal N(A_t, \Sigma)$$ where $$\Sigma$$ is a covariance matrix representing this joint distribution. 

The experiments in EigenDEXplore [\[2\]](#ref-gupta2026eigendexplore) show that just incorporating this one change significantly improves several prior works on dexterous manipulation tasks. For instance, the average progress across $$4$$ manipulation tasks in SimToolReal [\[9\]](#ref-kedia2026simtoolreal) improved from $$33\%$$ to $$82\%$$. Improvements were also seen for DeXtreme [\[10\]](#ref-handa2022dextreme), DexMachina [\[11\]](#ref-mandi2025dexmachina) and SPIDER [\[12\]](#ref-pan2025spider). 

This idea in *EigenDEXplore* is particularly interesting because of the way in which human data is used to inform the final policy. This initial human data is not used as “pretraining” to prime the network with an initial distribution to start from, but rather to guide the shape of the probability distribution centered around a mean initially predicted by the reinforcement policy network itself. 

How is this work related to *Catch It All!*? Well, at the moment *Catch It All!* also trains its policy using PPO, where actions for the trajectories are sampled from independent Gaussians for each joint. One can ask whether this pipeline would benefit from the *EigenDEXplore* technique. One can imagine obtaining typical “catching” hand poses from footage of sports videos, for example: cricket or ultimate frisbee, or even two-handed catches as in basketball or rugby. Once again after retargetting these could be used to obtain principal components and inform the covariance matrix of the Gaussian from which actions are sampled. It would be interesting to verify if such a modification could improve the performance of *Catch It All!*, particularly for oddly shaped objects which was mentioned as a limitation. 

## 4 RMA

The paper *RMA* by Kumar et al. (2021) [\[3\]](#ref-kumar2021rma) studies the problem of quadruped locomotion in varying terrains. The solution they obtain bears resemblance to the solution for catching objects in *Catch It All!*. 

<figure markdown="1" id="fig:rma-pipeline" style="text-align:center; margin:1.5em 0;">

<img src="/assets/catching-general-objects/rma-figure2.png" alt="RMA&#x27;s training and deployment pipeline, with a base policy and an adaptation module that estimates environmental factors from recent states and actions. Reproduced from Figure 2 of Kumar et al. [3]." style="width:80%; height:auto;">

<figcaption markdown="span">**Figure 4:** RMA's training and deployment pipeline, with a base policy and an adaptation module that estimates environmental factors from recent states and actions. Reproduced from Figure 2 of Kumar et al. [\[3\]](#ref-kumar2021rma).</figcaption>

</figure>

In *Catch it All!*, an expert policy trained using privileged information about the object positions performs quite well. Similarly the *RMA* paper observes that an expert policy with privileged information, in this case terrain friction coefficient, terrain height, payload mass, etc performs well. 

The problem in both cases is that in the real world, these privileged values are not directly available to the robot. In *Catch It All!*, a noisy position estimate from egocentric images is available, and in *RMA*, the robot's own previous state and action history is available from which it must infer properties of the privileged information. 

*Catch It All!* addresses this problem by training the entire student policy to mimic the expert policy's behaviour using DAgger [\[6\]](#ref-ross2011dagger) ([Figure 3](#fig:catch-it-all-method)). Here *RMA* takes a different approach. The idea here is: given the privileged information, the expert policy performs quite well, so the remaining task for the student policy is to well-approximate the necessary details about the privileged information. If this is accurately estimated, the student can reuse the expert policy with this input estimate. Thus, the whole policy need not be learned. 

In order to execute this, the first step in *RMA* is to learn an encoding module $$\mu$$ that maps the $$e_t$$, the privileged information at time $$t$$, to a lower dimensional latent representation $$z_t$$. $$\mu$$ is trained along with the expert policy $$\pi$$ for the same walking reward (see Phase 1 of [Figure 4](#fig:rma-pipeline)). The hope is $$z_t$$ captures features of the privileged information relevant to walking. 

Then in Phase 2, an adaptation module $$\phi$$ is trained to predict latent representation $$z_t$$ from the noisy information–in this case the robot's own walking history of states and actions. This is done via supervised learning, since $$e_t$$ is always available for a given history in simulation, and $$\mu(e_t)$$ provides the learning target. [Note that DAgger is used here as well, but only to train the adaptation module $$\phi$$, not the entire policy]. 

The final deployed policy consists of the adaptation module $$\phi$$ learned by the student to predict $$z_t$$ and the base policy $$\pi$$ trained by the expert (Part B of [Figure 4](#fig:rma-pipeline)). 

Can *Catch It All!* benefit from a training pipeline more similar to *RMA*? One reason to test whether this is the case is that in *RMA*, the performance of the student is quite close to that of the teacher as shown in [Table 3](#tab:rma-simulation-results). The last row is the teacher (labelled “Expert”) with a  success rate (76.2%), whereas the student policy in the fifth row (labelled “RMA”) achieves a success rate of $$73.5\%$$. We note here that is not entirely clear from the paper what counts as a success in *RMA* (Walking a certain number of steps without falling? Covering some minimum distance?), but for whatever definition, the student has not degraded much from the teacher.  However, in *Catch It All!*, the performance of the student degrades from the teacher by more than 20 percentage points for underhand throws in sim, and by about 25 percentage points for underhand throws in sim-to-sim transfer (see [Table 1](#tab:catch-it-all-evaluations), row 3 (teacher) and row 5 (student)). (We also note that surprisingly, student does much better than the teacher by about 15 percentage points in sim-to-sim transfer.) Thus, it may be worth testing the RMA pipeline for *Catch It All!* to see if the student can maintain the performance of the teacher. 

We note that these are extremely different settings with different types of data, so the RMA pipeline could also turn out to not be useful here. 

<figure markdown="1" id="tab:rma-simulation-results" style="text-align:center; margin:1.5em 0;">

<img src="/assets/catching-general-objects/rma-table2.png" alt="Simulation results comparing RMA with baseline methods and the expert policy. Reproduced from Table II of Kumar et al. [3]. Reference numbers within the table refer to the original paper." style="width:100%; height:auto;">

<figcaption markdown="span">**Table 3:** Simulation results comparing RMA with baseline methods and the expert policy. Reproduced from Table II of Kumar et al. [\[3\]](#ref-kumar2021rma). Reference numbers within the table refer to the original paper.</figcaption>

</figure>

## 5 Conclusion

In this article, I reviewed the paper *Catch It All!* and discussed connections with two other works. I gave three main experiments to test: (1) whether a simpler baseline that only has a claw action could achieve similar performance, (2) whether a more structured exploration as in *EigenDEXplore* could improve performance, and (3) whether adopting an RMA-style training pipeline could help the student policy maintain the performance of the teacher policy. On the more ambitious side: how difficult is catching when the humanoid itself is in motion? Can such a thing be done in the academic setting?

I enjoyed reading all these papers both because of the key ideas contained in them and their full stack approach—all these papers did simulations but also showed demonstrations in real. I would enjoy working on such projects that include a hardware component.

## References

\[1\] Arth Shukla and Kehlani Fay and Huaze Liu and Darin Djapri and Alexiy Buynitsky and Nicklas Hansen. *Catch It All!: Generalizable Dynamic Catching with a Dexterous Hand*. [arXiv:2610.39044](https://arxiv.org/abs/2610.39044). 2026.
{: #ref-shukla2026catchitall}

\[2\] Harsh Gupta and Tyler Ga Wei Lum and Changhao Wang and Chuer Pan and C. Karen Liu and Jeannette Bohg and Shuran Song. *EigenDEXplore: Structured Exploration for Dexterous Manipulation with Human Priors*. [arXiv:2610.07681](https://arxiv.org/abs/2610.07681). 2026.
{: #ref-gupta2026eigendexplore}

\[3\] Ashish Kumar and Zipeng Fu and Deepak Pathak and Jitendra Malik. *RMA: Rapid Motor Adaptation for Legged Robots*. [arXiv:2107.04034](https://arxiv.org/abs/2107.04034). 2021.
{: #ref-kumar2021rma}

\[4\] Nikhila Ravi and Valentin Gabeur and Yuan-Ting Hu and Ronghang Hu and Chaitanya Ryali and Tengyu Ma and Haitham Khedr and Roman Rädle and Chloe Rolland and Laura Gustafson and Eric Mintun and Junting Pan and Kalyan Vasudev Alwala and Nicolas Carion and Chao-Yuan Wu and Ross Girshick and Piotr Dollár and Christoph Feichtenhofer. *SAM 2: Segment Anything in Images and Videos*. [arXiv:2408.00714](https://arxiv.org/abs/2408.00714). 2024.
{: #ref-ravi2024sam2}

\[5\] Kehlani Fay and Darin Djapri and Anya Zorin and James Clinton and Ali El Lahib and Hao Su and Michael T. Tolley and Sha Yi and Xiaolong Wang. *House of Dextra: Cross-Embodied Co-Design for Dexterous Hands*. International Conference on Learning Representations. 2026.
{: #ref-fay2026houseofdextra}

\[6\] Stéphane Ross and Geoffrey J. Gordon and J. Andrew Bagnell. *A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning*. Proceedings of the Fourteenth International Conference on Artificial Intelligence and Statistics, Proceedings of Machine Learning Research, vol. 15, pp. 627–635. PMLR. [arXiv:1011.0686](https://arxiv.org/abs/1011.0686). 2011.
{: #ref-ross2011dagger}

\[7\] Lightwheel. *EgoSuite-Open100K: The Largest Fully-Annotated Open Egocentric Human Dataset*. Dataset release. <https://lightwheel.ai/media/egosuite-open100k>. 2026.
{: #ref-lightwheel2026egosuite}

\[8\] Kailin Li and Puhao Li and Tengyu Liu and Yuyang Li and Siyuan Huang. *ManipTrans: Efficient Dexterous Bimanual Manipulation Transfer via Residual Learning*. Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, pp. 6991–7003. [arXiv:2503.21860](https://arxiv.org/abs/2503.21860). 2025.
{: #ref-li2025maniptrans}

\[9\] Kushal Kedia and Tyler Ga Wei Lum and Jeannette Bohg and C. Karen Liu. *SimToolReal: An Object-Centric Policy for Zero-Shot Dexterous Tool Manipulation*. [arXiv:2602.16863](https://arxiv.org/abs/2602.16863). 2026.
{: #ref-kedia2026simtoolreal}

\[10\] Ankur Handa and Arthur Allshire and Viktor Makoviychuk and Aleksei Petrenko and Ritvik Singh and Jingzhou Liu and Denys Makoviichuk and Karl Van Wyk and Alexander Zhurkevich and Balakumar Sundaralingam and Yashraj Narang and Jean-Francois Lafleche and Dieter Fox and Gavriel State. *DeXtreme: Transfer of Agile In-Hand Manipulation from Simulation to Reality*. [arXiv:2210.13702](https://arxiv.org/abs/2210.13702). 2022.
{: #ref-handa2022dextreme}

\[11\] Zhao Mandi and Yifan Hou and Dieter Fox and Yashraj Narang and Ajay Mandlekar and Shuran Song. *DexMachina: Functional Retargeting for Bimanual Dexterous Manipulation*. [arXiv:2505.24853](https://arxiv.org/abs/2505.24853). 2025.
{: #ref-mandi2025dexmachina}

\[12\] Chaoyi Pan and Changhao Wang and Haozhi Qi and Zixi Liu and Homanga Bharadhwaj and Akash Sharma and Tingfan Wu and Guanya Shi and Jitendra Malik and Francois Hogan. *SPIDER: Scalable Physics-Informed Dexterous Retargeting*. [arXiv:2511.09484](https://arxiv.org/abs/2511.09484). 2025.
{: #ref-pan2025spider}

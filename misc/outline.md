Abstract - This work develops a data-driven method to model unknown attacks on cyber physical systems. With technology evolving faster than ever before, the security of Cyber Physical Systems (CPS) has never been more important. CPS are often subject to adversarial attacks that can cause unexpected shutdowns or catastrophic malfunction. We provide a tool that can help aid with the security of CPS. Supervisory control is a broad mathematical framework used to model interconnected CPS as discrete event systems (DES). We model the CPS with finite state transducers (FSTs) rather than automata; This differentiates our mathematical framework from standard supervisory control. In classical supervisor control, a supervisor is designed to restrict the plant to a desired set of trajectories. This design process requires accurate models of the plant, potential attackers and the desired trajectories. The attacker models are often unknown in practice. Using this conundrum as motivation we present our spectral learning for supervisory control (SLSC) algorithm that learns the language and structure of an attack model from samples.
 
I.	Introduction 
a.	Relevance of Supervisory Control for Engineering community and CPS attack
i.	General Description of Sup Control with attackers
ii.	Applications in Engineering
iii.	Claim Sup design is important and needs to consider attackers CRITICAL TO REINFORCE WITH SOURCES HERE
b.	FSM Modeling 
i.	Broad overview of how Plant, Supervisors, and Attackers are modeled by attackers 
1.	Mention current sup design plans require full attacker knowledge in contrast to this work. 
2.	FSM in network communications 
c.	Our contributions 
i.	Spectral learning algorithm to learn automaton from samples 
ii.	Compare to L star. 
1.	Similar strategy when choosing mask (basis)
2.	No queries or verification available. 
iii.	Applies to standard sup control framework with automaton and FST sup control
d.	Paper outline 
II.	Problem Formulation 
a.	Definitions of FSTs
i.	FSTs Lemma 1 – Any observable FST can be represented by deterministic transition arrays: initial weight vector (t_0), final weight vector (t_f), and |I|*|O| transition matrices (T_chi). Thus, learning these arrays equivalently learns the FST. 
ii.	Knowing the regular language accepted by an FST is equivalent to knowing WFA function/truth function (f:Sigma* --> {0,1}). 
iii.	Hence the FST tuple, transition arrays, and f provide the same language.
iv.	FSTs are more natural representation of CPS system. 
a.	Input/output messages
b.	Tractable composition when attackers, plant and supervisors are FSTs
b.	Sup control with attackers 
1.	Quick example of how sup control works with attack FSTs in conjunction with fig. 2
2.	Timeline Explanation copy from journal as it is thorough and clear
3.	Control goal
4.	Resilient Supervisor formula
5.	Prior results assume model for attacker is known 
a.	Give a couple sources that do the same for their supervisor design. 
e.	Supervisor Design from Attack history 
i.	Claim current sup design relies on attack models and desired plant trajectory.
1.	MANY SOURCES
ii.	Claim it is unrealistic to assume full knowledge of attack models. 
iii.	Therefore, we aim to learn attack models from samples. 
1.	Samples collected during testing phase ref fig 1
2.	Samples -> attack model -> sup design
III.	Learning Attacker FSTs from Samples
f.	Informal goal/theorem - If given a sufficient sample of words, { chi_1, chi_2, …, chi_n} from an observable attacker FST, we can determine the FST representing such an attacker. 
i.	Mention that this idea will be formalized with a theorem later.
g.	Since many different FSTs can have the same language, we are only interested in finding an FST that has the same language as A.
h.	SLSC gives attacker FST in form of transition matrices  
i.	Lemma 1 demonstrates that this is equivalent to learning an FST with the same language as the attacker.
i.	Novelty of SLSC provides structure of FST
IV.	SLSC Algorithm
j.	Intuition 
i.	The truth/WFA func can be defined by transition arrays.
1.	Mention again that f, transition arrays and FST graph provide the same regular language.
ii.	Introduce pre, post functions 
1.	Give definitions regarding feasibility and what they tell you about a prefix/suffix.
iii.	If pre, post are known we can use them to solve for transition matrices. 
iv.	Change of basis matrices lead to different transition matrices and pre, post func. More precisely, fixing the pre, post funcs fixes the transition matrices. 
v.	If a set of transition arrays define f then a COB matrix*transition arrays defines new transition arrays that also provide the same f.
1.	Theorem 1 – The transition arrays defining an f for a regular language are not unique. Any invertible (COB) B provides a new transition array representation Moreover, for every transition array representation of a regular f there is a unique pre, post.
k.	Data Organization
i.	Choice of Basis
1.	Hankel matrix def (make reference to observation table in L star)
a.	Give definitions for masks and basis
b.	Sufficient samples that lead to a basis for f
2.	Hankel Subblock construction
a.	Subblock definitions
b.	Analogous to closed and consistent requirements in L star algorithm
3.	Explain why H_z is in space(H_Theta) if H_Theta is a basis.
l.	Factorization
i.	Purpose - Basis, subblocks and factorization provide transition arrays that represent f 
1.	Full rank factorization and data organization allow us to solve for T_x, T_inf, T_0.
a.	Lemma 2 – The rank of a Hankel matrix (observation table) for an FST, F, equals the number of states in the minimal f.
b.	Lemma 3 – If Theta is a basis for A then the transition arrays derived from H_theta and H_z represent f.  
c.	We know now the language of attacker FST (f), but we desire structure of FST which leads into our addition to standard spectral learning.
2.	Explain how Hankel factorization fixes pre, and post.
3.	Factorization -> Transition Matrices -> attacker model -> sup design
a.	Can only learn attacker model from transition matrices of a specific form. 
ii.	Singular Value Decomposition 
1.	Full Rank Decomposition 
2.	algorithm flexibility. 
m.	(Hunt for) Deterministic transition arrays provide structure of FST – Explain desire for specific factorization of H_theta with B (COB matrix) and define deterministic transition matrices and factorization.  
i.	Since, we assume FST is observable then there exists deterministic transition arrays defining f and the language accepted by FST (Lemma 1)  (a)
ii.	Deterministic Factorization of H_Theta is equivalent to having deterministic transition arrays. -> (b)
1.	Lemma 4 – For every full rank factorization of H_Theta representing an FST, there exists a unique pre, post and (by theorem 1) unique minimal rank transition arrays representing pre, post.
2.	Theorem 2 – The transition arrays defining A will be deterministic if and only if H_Theta has been factorized with a deterministic factorization.
iii.	Factorization Adjustment (Hunt for B)
1.	Lemma 5 - For any two full rank factorizations of a matrix H = P*S = P_1*S_1 there exists a unique invertible matrix such that P*B = P_1 and B^-1*S = S_1 -> (c)
2.	Knowledge of (b->existence of deterministic factorization and observable assumption) and (c->existence of COB matrix that gives deterministic factorization) allows us to solve for deterministic factorization from original SVD factorization.
3.	Shows what COB matrix maps a factorization to the deterministic factorization.
a.	Lemma 6 – The COB matrix B derived from P in SPS algorithm enforces the factorization P, S to be deterministic.
iv.	Deterministic factorization leads to deterministic transition arrays (a) that give minimal FST that has the same language as original sampled FST.
1.	Theorem 3 – Let A be an FST with associated Hankel matrix, H and mask OMEGA. If OMEGA is a basis for H then SPS algorithm provides the minimal transition arrays defining language of A.
V.	Toy Example
n.	Step by step spectral learning and COB selection with sup control example from problem formulation section  
o.	Hand waves over openfst and sup design after attacker model is known. 
VI.	Simulation 
p.	Showcases that algorithm works with realistic case study
VII.	Conclusion - We implemented a new method to design resilient supervisory controllers for arbitrary cyber-physical systems. Serially combined Finite state transducers were used to model the plant, supervisor, and attackers in our abstraction of a cyberphysical system. A successful supervisor restricts the plant to desired graph paths by dictating the plant’s input messages. Our method uses spectral learning to construct a model for both sensor and actuator attackers from recorded attacker behavior. Supervisor design is derived from these models. Our primary contributions consist of the spectral learning algorithm and the problem framework.

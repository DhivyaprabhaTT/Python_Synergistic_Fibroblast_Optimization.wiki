Welcome to the Python_Synergistic_Fibroblast_Optimization wiki!
# Synergistic Fibroblast Optimization

Synergistic Fibroblast Optimization (SFO) is a [bio-inspired computing algorithm](https://en.wikipedia.org/wiki/Bio-inspired_computing) for [global optimization](https://en.wikipedia.org/wiki/Global_optimization). It is inspired by the intellectual behaviour of [fibroblast](https://en.wikipedia.org/wiki/Fibroblast) cellular organism in the dermal wound healing process. It is originally attributed to the team members of T.T. Dhivyaprabha, P. Subashini and M. Krishnaveni in 2016.
## Metaphor 

SFO algorithm consists of discrete unit of [cells](https://en.wikipedia.org/wiki/Cell_(biology)) (cn) and continuous unit of collagen deposition (Cm) found in the [extracellular matrix (ecm)](https://en.wikipedia.org/wiki/Extracellular_matrix). The moving nature of cell has its own position (xn) and velocity (vn), which are continuously survival for finding the global optimum in the n-dimensional problem space. For every [iteration](https://en.wikipedia.org/wiki/Iteration), cells are randomly chosen a collagen, evaluate its fitness using [objective function](https://en.wikipedia.org/wiki/Fitness_function) and compare with the optimal solution cbesti-1 (“previous best”). Cell with fittest value is considered as the best solution cbesti (“current best”) and it successively determines next movement using the position and velocity updating equation. Then, the remodelling of collagen is updated in the ecm at every iteration. Cells are continuously evolved to yield global optimum (minima or maxima) by randomly chosen candidate solution (collagen deposition) found in extracellular matrix. In the given spatial co-ordinates, fibroblasts are flown in a scattered way, and it slowly converges to find the best solution which helps to avoid the cells trapped in the [local optimum](https://en.wikipedia.org/wiki/Local_optimum). The parameter consists of cell speed and diffusion coefficient acts as an external force that enforce cells to maintain swarm diversity in the problem space and slowly converge to the optimal solution. It is believed that fibroblast has memory based approaches which use knowledge on the previous search space to advance the search after a change.  The collaborative and self-adaptive nature of fibroblast, to heal the wounds, is greatly associated with [evolutionary algorithm ](https://en.wikipedia.org/wiki/Evolutionary_algorithm) strategy to discover global optimum in the search space. 
## Algorithm

**Pseudo code**

**Begin**

1.	Initialize the population of fibroblast cells (c) with the random generation of position (x), velocity (v) and collagen deposition (C) defined in extracellular matrix (ecm) in the search space.
2.	The control parameters of cell speed and diffusion coefficient are defined.
3.	Formulate the objective function F(C) for fitness evaluation.

while (t < maximum number of iterations)

	for i = 1 : n (all n cells)

		if (c(Ci-1) > c(Ci))   

			Modify the Ci as current best solution

			Evaluate the new solution and update position and velocity of cells

		end if

     end for

         Rank collagen deposition and update in ecm 

end while

         Post processing and visualization of results 

End

## See also 

[List of metaphor-based metaheuristics](https://en.wikipedia.org/wiki/Metaheuristic)
## References 

1.	Paul Di Milla, A., Kenneth Barbee, Douglas Lauffenburger, A. (1991). Mathematical model for the effects of adhesion and  mechanics on cell migration speed. Journal of Biophys. 60, pp. 15-37.
2.	 John Dallon, C., and Jonathan Sherratt, A. (1998). A mathematical model for fibroblast and collagen orientation. Bulletin  of Mathematical Biology, 60, pp. 101-129.
3.	Steven McDougall, John Dallon, Jonathan Sherratt, Philip Maini. (2006). Fibroblast migration and collagen deposition during dermal wound healing: mathematical modeling and clinical implications. Philosophical Transactions of the Royal Society, 364, pp. 1385-1405.
## Further reading 

1.	P. Subashini, T.T. Dhivyaprabha, M. Krishnaveni. Synergistic Fibroblast Optimization. In: Dash S., Vijayakumar K., Panigrahi B., Das S. (eds) _Artificial Intelligence and Evolutionary Computations in Engineering Systems. Advances in Intelligent Systems and Computing_, vol. 517, Springer, Singapore, 2017, pp. 285-294. Print ISBN: 978-981-10-3173-1, online ISBN: 978-981-10-3174-8, DOI = 10.1007/978-981-10-3174-8_25.
2.	T.T. Dhivyaprabha, P. Subashini, M. Krishnaveni. Synergistic Fibroblast Optimization: A Novel Nature Inspired Computing Algorithm. _Springer - Frontiers of Information Technology & Electronic Engineering_, vol. 19, no. 7, 2017, pp. 815-833 ISSN 2095-9184 (print); ISSN 2095-9230 (online), pp. 815–833, DOI: http://dx.doi.org/10.1631/FITEE.1601553.
3.	P. Subashini, T.T. Dhivyaprabha, M. Krishnaveni, G. Vedha Viyas. Synergistic Fibroblast Optimization Based Improved Reinforcement Learning For Intelligent Assistive Device. _IEEE Symposium Series on Computational Intelligence (SSCI)_, Honolulu, Hawaii, USA, 27th Nov -1st Dec 2017, pp. 2015-2022, Electronic ISBN: 978-1-5386-2726-6, Print on Demand (PoD) ISBN: 978-1-5386-2727-3, DOI: http://dx.doi.org/10.1109/SSCI.2017.8280942. 
4.	T.T. Dhivyaprabha, P. Subashini, M. Krishnaveni, N. Santhi, Ramesh Sivanpillai, G. Jayashree. A Novel Synergistic Fibroblast Optimization based Kalman Estimation Model for Forecasting Time-series Data. _Springer Evolving Systems An Interdisciplinary Journal for Advanced Science and Technology_, vol. 10, no. 2, 2019, pp. 205-220. ISSN: 1868-6478, DOI: https://dx.doi.org/10.1007/s12530-018-9217-0
5.	T.T. Dhivyaprabha, P. Subashini. Multi-objective Optimization for Smart Energy Grids using Synergistic Fibroblast Optimization Algorithm. _IEEE International Conference on Renewable Energies, Power Systems and Green Inclusive Economy_. Casablanca, Morocco, 23rd – 24th April 2018, pp. 1-6, Electronic ISBN: 978-1-5386-8515-0, USB ISBN: 978-1-5386-8514-3, PoD ISBN: 978-1-5386-8516-7, DOI: https://dx.doi.org/ 10.1109/REPSGIE.2018.8488801.

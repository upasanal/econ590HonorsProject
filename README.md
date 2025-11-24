# ECON 590 Honors Project: A Dynamic Two-Country Model of Labor Allocation

**Author:** Upasana Lamsal

**Professor:** Dr. Marlon Azinovic-Yang

## Overview 

This project builds and solves a dynamic two-country model where a social planner allocates labor across two countries to maximize overall utility. Moving labor between countries is costly, and in later stages the productivity of Country 1 follows a stochastic process. The code is organized into three stages that gradually increase the complexity of the problem:

1. **Stage 1**: Deterministic model with equal productivity
2. **Stage 2**: Value function iteration with stochastic productivity
3. **Stage 3**: Simulation of migration, output growth, and their correlation

The full project uses tools introduced in earlier ECON 590 notebooks, including:

* Bellman equation 
* Value function iteration on grids
* Interpolation 
* Simulation over time

This README explains what each part of the code does, the main functions implemented, and how they fit together to produce the final results.

## Stage 1: Deterministic model with equal productivity 

### Purpose:

Stage 1 sets up a model where both countries have the same productivity and the planner chooses how to allocate labor between them. The main goal is to solve the planner’s problem and understand steady-state labor allocation when there is no uncertainty/productivity differences.

### Key Functions

~~~
def utility(C)
~~~
This function computes the agent’s period utility from consumption using the constant relative risk aversion specification introduced in Notebook 2:

~~~
def production(A, L, alpha, shock=0.01)
~~~

This function returns output in a given country for a chosen labor allocation

* A: productivity
* L: labor share in that country
* alpha: curvature parameter
* const: numerical fix to avoid zero output when $L=0$


~~~
def moving_cost(L_now, L_next, const):
~~~

This computes the migration cost. 


After defining the economic environment and the functions above, Stage 1 constructs the Bellman equation over a grid of possible labor shares. For each grid point, the planner chooses next period’s labor to maximize:

$$
V(L_t^1) =
\max_{L_{t+1}^1} 
\Big[
U(C_t) + \beta V(L_{t+1}^1)
\Big]
$$

The alligning code for 

~~~
def value_function_iteration(beta=beta, tol=1e-6, max_iter=500):

~~~

* Loops over all values of $L_t$
* Loops over all possible $L_{t+1}$
* Computes output, consumption, and utility
* Saves the value maximizer
* Repeats until convergence

### Output of Stage 1

* Value function 
* Policy function 
* Steady-state labor allocation 
* Plots of value and policy functions


## Stage 2: Adding Stochastic Productivity

Stage 2 expands the model by introducing a stochastic process for productivity in Country 1. The productivity $A^1 $ moves:


- **0.7** = low productivity (Country 1 is temporarily weak)
- **1.0** = normal productivity
- **1.3** = high productivity (Country 1 becomes more attractive for labor)

The transition matrix dictates probabilities of moving productivities.

The Bellman equation now includes expectation:
$$
V(A_t^1, L_t^1)
=
\max_{L_{t+1}^1}
\Big[
u(C_t)
+
\beta\,E\big[\,V(A_{t+1}^1, L_{t+1}^1)\,\big]
\Big].
$$



### Key Components in Stage 2
* Separate value functions and policy functions for each productivity state
* Expected value computation inside the Bellman loop
* Interpolation to smooth the value function between grid points
* Main Function:
~~~
def value_function_iteration_stochastic(beta=beta, tol=1e-6, max_iter=500):
~~~

This function implements the bellman equation discussed above. It:

- Builds three value functions — one for each productivity state
- For each state and labor level, it tries every possible next-period labor choice
- Computes consumption, utility, and the expected continuation value using the transition matrix
- Updates the value function until convergence



### Results of Stage 2
* Value function for each productivity state
* Policy function for each productivity state
* **Economic intuition**: When productivity in Country 1 is high, the planner moves more labor there, but migration costs slow down adjustment.


## Stage 3: Simulation and Migration–Output Correlation

After solving the dynamic programming problem in Stage 2 and obtaining optimal policy functions for each productivity state, Stage 3 studies how the economy behaves over time. The goal is to understand how labor reallocates in response to productivity fluctuations and how these flows relate to output growth, using the correlation between migration and output growth, which is ultimately used to answer the research question.


### Migration Rate

The migration flow into Country 1 is defined as:
$$
I_t = L_{t+1} - L_t.
$$

in the code as 
~~~
migration_change = L_sim[1:] - L_sim[:-1]
~~~
and the **relative migration rate** is:

$$
\text{Migration Rate}_t = \frac{I_t}{L_t}.
$$

in the code as 
~~~
migration_rate = migration_change / L_sim[:-1]
~~~

### Output Growth

Total output is: 
$$
Y_t = Y_t^1 + Y_t^2,
$$

with country-level production given by 
$$
Y_t^1 = A_t^1 (L_t^1)^{\alpha} + 0.01, \quad
Y_t^2 = A_t^2 (L_t^2)^{\alpha} + 0.01
$$

with code:
~~~
Y1 = A1_grid[A_sim] * (L1 ** alpha) + 0.01
Y2 = A2 * (L2 ** alpha) + 0.01
~~~


in the code as 
~~~
Y_total = Y1 + Y2
~~~

Output growth rate is then:

$$
g_t = \frac{Y_t}{Y_{t-1}} 
$$

in the code as 
~~~
output_growth = Y_total[1:] / Y_total[:-1]
~~~

### Correlation Between Migration & Output Growth

Using numpy's corrcoef, the code computes

$$
\text{corr}(\text{Migration Rate}_t,\ g_t)
$$

A positive correlation means migration and output rise and fall together.

A negative correlation means they move in opposite directions.

In the simulation, the correlation is slightly negative.

### Interpretation

Migration responds immediately to productivity shocks (when uncertainty is highest), while output responds one period later after labor reallocation takes effect. This one-period phase shift produces a small negative correlation even though the series look visually similar.


## How Everything Fits Together

The full project is structured around the dynamic programming tools developed in ECON 590. Each stage adds a layer of realism, with

1. Stage 1: Defines the basic economic environment and solves the deterministic Bellman equation
2. Stage 2: Introduces uncertainty in productivity and solves a stochastic Bellman equation with expectations
3. Stage 3: Uses the Stage 2 policy functions to compute migration and output rates and simulate the economy

## Research Question

The project answers the question:

How do productivity fluctuations and migration/moving costs shape optimal labor allocation, and what dynamic relationship emerges between migration flows and output growth in a two-country economy?

The model shows that:

* Labor moves toward the more productive country, but migration costs slow adjustment.

* When productivity becomes volatile, labor avoids extreme concentrations to reduce exposure to risk.

* Migration and output growth appear visually similar, but their correlation is slightly negative due to timing differences in how labor and output respond to productivity shocks.

This project, encapsulated in projectCode.ipynb Jupyter notebook, provides a comprehensive explanation for why labor may not fully relocate to the most productive region when shocks are uncertain and costly to respond to.
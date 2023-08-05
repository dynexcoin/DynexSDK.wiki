The previous chapters presented a high-level explanation of solving problems on the Dynex Platform, using an intuitive approach. This chapter starts you off on your journey to mastering more methodical techniques.

# Problem Formulation
To map a problem to a quadratic model, you can try the following steps.

## 1. Write out the objective and constraints.

This should be written out in terms of your problem domain, not necessarily in math format.

- The **objective of a problem** is what you are looking to minimize.

- A **constraint in a problem** is a rule that you must follow; an answer that does not satisfy a given constraint is called infeasible, it’s not a good answer, and might not be usable at all. For example, a travelling salesperson cannot be in two cities at once or the trucks in your problem may not be able to hold more than 100 widgets.

There may be more than one way to interpret your problem in terms of objectives and constraints.

## 2. Convert objective and constraints into math expressions.

Decide on the type of variables to best formulate it:

   - **Binary:** Does your application optimize over decisions that could either be true (or yes) or false (no)? For example,

     - _Should the antenna transmit or no?_

     - _Did a network node experience failure?_

   - **Discrete:** Does your application optimize over several distinct options? For example,

     - _Which shift should employee X work?_

     - _Should the state be colored red, blue, green or yellow?_

   - **Integer:** Does your application optimize the number of something? For example,

     - _How many widgets should be loaded onto the truck?_

   - **Continuous:** Does your application optimize over an uncountable set? For example,

     - _Where should the sensor be built?_

Once you think of a problem in these terms, you can assign a variable for each question.

Next ask about the degree the problem can likely be formulated as:

   - **Quadratic:** Are its relationships defined pairwise? For example,
     - _Is each pair of people in the network either friendly or hostile?_

   - **Higher-Order:** Does your application have relationships between multiple variables at once? For example,
     - _Simulating an AND gate_

Next, transform objective and constraints into math expressions. For binary variables, this can often be done with truth tables if you can break the problem down into two- or three-variable relationships. For other variables and non-quadratic degrees, you can try techniques such as Non-Quadratic (Higher-Degree) Polynomials and Dimod tools such as Higher-Order Models or PyQUBOs Mathematical Expressions.

## 3. Reformulate as a quadratic model.

Different types of expressions require different strategies. Expressions derived from truth tables may not need any adjustments. There are a variety of reformulation techniques; some common reformulations are:

- **Squared terms**: QUBO and Ising models do not have squared binary variables. In QUBO format, its 0 and 1 values remain unchanged when squared, so you can replace any term 𝑥2𝑖 with 𝑥𝑖. In Ising format, its -1 and +1 values always equal 1 when squared, so you can replace any term 𝑠2𝑖
 with the constant 1.

- **Maximization to minimization**: if your objective function is a maximization function (for example, maximizing profit), you can convert this to a minimization by multiplying the entire expression by -1. For example: arg max(3𝑣1+2𝑣1𝑣2)=arg min(−3𝑣1−2𝑣1𝑣2)

- **Equality to minimization**: if you have a constraint that is an equality, you can convert it to a minimization expression by moving all arguments and constants to one side of the equality and squaring the non-zero side of the equation. This leaves an expression that is satisfied at its smallest value (0) and unsatisfied at any larger value (>0). For example, the equation 𝑥+1=2 can be converted to min𝑥[2−(𝑥+1)]2, which has a minimum value of zero for the solution of the equation, 𝑥=1.

This approach is useful also for (𝑛𝑘) constraints (selection of exactly 𝑘 of 𝑛 variables), where you disfavour selections of greater or fewer than 𝑘 variables with the penalty 𝑃=𝛼(∑𝑛𝑖=1𝑥𝑖−𝑘), where 𝛼 is a weighting coefficient (see penalty method) used to set the penalty’s strength.

## 4. Combine expressions

Once you have written all of the components (objective and constraints) as quadratic models, for example BQMs, make a final BQM by adding all of the components. Typically you multiply each expression by a constant that weights the different constraints against each other to best reflect the requirements of your problem. You may need to tune these multipliers through experimentation to achieve good results. You can see examples in our code examples.

# Ising and QUBO Formulations

The following table compares Ising and QUBO notation and related terminology:

![Notation conventions](https://github.com/dynexcoin/DynexSDK/blob/main/img/ising_qubo_notations.png)

Some problems may be easier to formulate or see better results with Ising over QUBO, and vice versa.



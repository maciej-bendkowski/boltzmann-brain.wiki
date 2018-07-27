## Welcome to the _Boltzmann Brain_ wiki!

*Boltzmann Brain* is a [Haskell](https://www.haskell.org/) library and standalone application meant for random generation of combinatorial structures. Using an **easy** and **intuitive** context-free text input representing a combinatorial specification of rational or algebraic objects, *Boltzmann Brain* allows its users to:

- **sample** random structures following the given input specification;
- **visualize** sampled objects using the [GraphViz](https://www.graphviz.org/) graph visualization software, and finally
 - **compile** a self-contained, dedicated analytic sampler for **optimal sampling efficiency**.

Remarkably, using *Boltzmann Brain* it is possible to **control the outcome distribution** of generated objects and, in particular, skew it to one needs. You provide the target distribution, we handle the sampling process for you!

**If you can specify it, you can sample it!**
# Titan
Titan is an Eclipse plug-in for Petri net Product Lines (PNPL). It allows the graphical definition of a PNPLs and the analysis of the following structural properties: state-machine, marked-graph, (extended) free-choice, and P- and T-invariants. 

Titan is built on top of [Eclipse](https://www.eclipse.org/) platform and [Eclipse Modeling Framework (EMF)](https://www.eclipse.org/modeling/emf/). Its core components are the Petri nets Sirius Editor, based on [Sirius](https://www.eclipse.org/sirius/), which integrates [FeatureIDE](https://featureide.github.io/) to specify Feature Models. Titan internally uses the [JaCoP](https://www.lth.se/jacop/) Java library as CP solver for invariant analysis and [Sat4J](https://www.sat4j.org/) solver for the analysis of state-machine, marked-graph, and (extended) free-choice.

## Publications
1. Elena Gómez-Martínez, Juan de Lara, Esther Guerra: **Extensible Structural Analysis of Petri Net Product Lines**. Trans. Petri Nets Other Model. Concurr. 15: 27-49 (2021). DOI: [https://doi.org/10.1007/978-3-662-63079-2_2](https://doi.org/10.1007/978-3-662-63079-2_2)
2. Elena Gómez-Martínez, Juan de Lara, Esther Guerra: **Towards Extensible Structural Analysis of Petri Net Product Lines**. PNSE@Petri Nets/ACSD 2019: 37-46. [pdf](http://ceur-ws.org/Vol-2424/paper3.pdf) 
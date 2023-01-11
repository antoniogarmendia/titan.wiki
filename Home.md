# Titan
Titan is an Eclipse plug-in for Petri net Product Lines (PNPL). It allows the graphical definition of PNPLs and the analysis of the following structural properties: state-machine, marked-graph, (extended) free-choice, and P- and T-invariants. 

Titan is built on top of [Eclipse](https://www.eclipse.org/) platform and [Eclipse Modeling Framework (EMF)](https://www.eclipse.org/modeling/emf/). Its core components are the Petri nets Sirius Editor, based on [Sirius](https://www.eclipse.org/sirius/), which integrates [FeatureIDE](https://featureide.github.io/) to specify Feature Models. Titan internally uses the [JaCoP](https://www.lth.se/jacop/) Java library as a CP solver for invariant analysis and [Sat4J](https://www.sat4j.org/) solver for the analysis of state-machine, marked-graph, and (extended) free-choice. It also transforms PNPL into [CPN Tools](https://cpntools.org/) to analyse dynamic properties.

## Screenshots

T-invariant analysis       |  PNPL analysis menu
:-------------------------:|:-------------------------:
<img src="https://github.com/antoniogarmendia/titan/blob/main/titan.project/wiki/screenshot_1.png" alt="Screenshoot showing T-invariant analysis" width="400"/> | <img src="https://github.com/antoniogarmendia/titan/blob/main/titan.project/wiki/screenshot_2.png" alt="Screenshoot showing the PNPL analysis menu" width="400"/>

## Source Code
Download Titan on [GitHub](https://github.com/antoniogarmendia/titan) site.
You can also find some [examples](https://github.com/antoniogarmendia/titan/tree/main/titan.project/samples).

## Publications
* Elena Gómez-Martínez, Esther Guerra, Juan de Lara, Antonio Garmendia: **Lifted Structural Invariant Analysis of Petri Net Product Lines**. Journal of Logical and Algebraic Methods in Programming (2023). Vol 130. pp. 100824. DOI: [https://doi.org/10.1016/j.jlamp.2022.100824](https://doi.org/10.1016/j.jlamp.2022.100824)
* Elena Gómez-Martínez, Esther Guerra, Juan de Lara: **Analysing Product Lines of Concurrent Systems with Coloured Petri Nets**. The 34th International Conference on Software Engineering and Knowledge Engineering, (SEKE 2022): 118-123. DOI: [https://doi.org/10.18293/SEKE2022-015](https://doi.org/10.18293/SEKE2022-015)
* Elena Gómez-Martínez, Juan de Lara, Esther Guerra: **Extensible Structural Analysis of Petri Net Product Lines**. Trans. Petri Nets Other Model. Concurr. 15: 27-49 (2021). DOI: [https://doi.org/10.1007/978-3-662-63079-2_2](https://doi.org/10.1007/978-3-662-63079-2_2)
* Elena Gómez-Martínez, Juan de Lara, Esther Guerra: **Towards Extensible Structural Analysis of Petri Net Product Lines**. PNSE@Petri Nets/ACSD 2019: 37-46. [pdf](http://ceur-ws.org/Vol-2424/paper3.pdf) 
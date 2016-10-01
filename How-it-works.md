**The Plugin is still actively being developed so this section is not complete. It will receive significant revisions as more features are added.**

### **Introduction**

[Transportation modelling](https://en.wikibooks.org/wiki/Fundamentals_of_Transportation/Modeling) branches out from the broader transportation planning discipline involves the development of  computer-based and other types of models as a representation of real life transportation systems and enables transportation stakeholder, to study agents behaviour and interactions within the transportation system. Traditional four-step transportation modelling involves trip generation, trip distribution, modal split and traffic assignment.For further details, [see](http://www.transportmodeller.com/). 

### **Structure**

As a plugin, AequilibraE adds transportation modelling functionality to the QGIS platform. The plugin is structured as follows: 

**Transportation Modelling**
* Trip Generation
* Trip distribution
* Modal Split
* Traffic Assignment

**GIS Tools**
* Node to area aggregation
* Transport Analysis Guidelines (TAG)

**Other utilities**
* Network Preparation
* Impedance matrix

**Network preparation**

At the heart of any traffic assignment problem, is its path finding procedure, which is often a shortest path algorithm. An important characteristic of network algorithms, however, is the connection between links. In fact, for algorithm application purposes, graphs are usually defined by a point of origin (or start), a point of destination (or end) and an associated cost. Line network shapefiles, however, have only the information on the coordinates of the extremities of each link, which does not allow for an efficient way of finding points of origin and points of destination for the links. In commercial transportation modelling software, this relation between nodes and links are kept automatically, which is not possible within a GIS platform such as QGIS. As a consequence, it was necessary to develop a procedure that could interpret the connectivity of a network by associating nodes to each link ends.Two possibilities were envisioned: The non-existence of any node information, thus requiring the generation of a node layer containing nodes for all link extremities (when a generic link layer is used, for example), and a case where a node layer corresponding to the network layer at hand is available (when the network being used was exported from a commercial software such as TransCAD and Cube, for example).


**GIS Tools**

* Node to area aggregation
* Transport Analysis Guidelines (TAG)

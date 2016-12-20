# AVENS

**AVENS** (**A**erial **VE**hicle **N**etwork **S**imulator) is part of a research project that aims to provide a simulation test bed for virtual experiments of network coverage and connectivity among Unmaned Aerial Vehicles (UAVs) flying in cooperation or sharing the same airspace. This is achieved by integrating LARISSA, X-Plane Flight Simulator and OMNeT++ Network Simulator.

[LARISSA](http://www.lsec.icmc.usp.br/larissa) (**L**ayered **AR**chitecture model for **I**nterconnection of **S**ystem**S** in u**A**sis) is an architecture model for Unmanned Aerial Systems (UASs) based on information obtained from both manned and unmanned aerial vehicles specialists and from this field study documents and papers.

[X-Plane](http://x-plane.com) is a flight simulator for personal computers that provides accurate flying qualities predictions, being used by pilots, engineers and enthusiasts.

[OMNeT++](http://omnetpp.org) is a discrete simulator that has gained popularity as a network simulator with the use of [INET framework](https://inet.omnetpp.org).

[AVENS](http://www.lsec.icmc.usp.br/en/avens) provides more accuracy and reliability for development and simulation of Unmanned Aerial Systems (UASs). Toghether with LARISSA, it can be used to model and validade a UAS, as well as simulating its flight behaviour and communication. LARISSA can be used to model and validade a UAS specification; with the use of [larissamodel2simulation](http://www.lsec.icmc.usp.br/larissa/13-larissa/79-larissa) tool network parameters are automatically exported to be used in OMNeT++ simulation. OMNeT++ is used together with X-Plane to simultaneously simulate flight behaviour and network connection. The integration between simulators is implementedby a plug-in on X-Plane side and a module on OMNeT++ side, both of them responsible for exchang-ing information through an XML file.

The following picture illustrates AVENS.

![AVENS structure](http://www.lsec.icmc.usp.br/images/AVENS.png)
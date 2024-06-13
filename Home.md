# Python Petri Nets analysis and simulation
## Project description
### Scope
The project started with a perception of scarctity of oss specifically available for simulating and analyzing Petri Networks. The packages found were either proprietary, used a lot of legacy software or came with several other unwanted functionalities. Looking at the rich literature of Petri Networks and the simplicity of the idea, this felt like a gap that should be filled (also, I needed something that would be easy to tweak and play around for my research).
One feature that I sought to implement and wasn't needed per se, was the convertion between OPNs (**O**bject **P**etri **N**ets) and common PNs (**P**etri **N**ets). This was specific to my research as I was modelling things as OPNs, but would like to use the qualitative analysis techniques of PNs, so I needed something to convert them.
### Goals
* Simplicity: to provide a simple means to simulate and analyze Petri Networks<sup>[1](#petrinets)</sup>
 and Object Petri Networks<sup>[2](#objectpetrinets)</sup>.
* High test coverage: made with testing at each step, not TDD necessarily, but with tests made as part of the dev process, rather than as an afterthought
* Extensibility of network types: as well as OPNs, many other types of Petri Networks can be easily converted to plain PNs, this should be easy to do.
* Extensibility of firing rules: to simulate the Petri Network, it is necessary to add some dynamic, either a predefined firing sequence or some rule for choosing the next transition, this should be easy to do as well.
### Current limitations
For now, the project has the following limitations
* Qualitative analysis not implemented
* Rendering of the simulation no implemented
* It is easy now to add new network types, but it currently lacks better practice regarding OOP patterns
## Target Audience<a name="targetaudience"></a>
This project was made for graduate researchers with some level of python programming knowledge.
## Scenarios
### Positive Scenario 1
A researcher, within the target audience, needs to understand how many tokens there will be in some place in the Petri Network after N steps, given a random rule for firing (each possible transition is equiprobable). The researcher must bu able to extract from the simulation the tokens at each place at each step and the firing sequence to create some charts to help illustrate the findings.

### Positive Scenario 2 (In Progress - needs to add the possibility of creating a custom step)
A researcher, within the target audience, has a model that is much easier to understand within the OPN framework and would be easy to achieve if only he could implement a custom firing rule.

### Negative Scenario 1

### Negative Scenario 2

# Technical Documentation
## Technical requirements and implementation
### Input
Requirements: 
* the PNet must receive a python dict with the network structure and initial tokens as input. 
* the dict must be validated both against a [json schema](https://json-schema.org/) and 
* the dict must be checked for the consistency of input network definitions (e.g. transitions do not refer to unknown places)
Implementation: the input implementation is obvious, the class is validated using the [PNetValidator](https://github.com/lhcnetop/petri_net/blob/main/petrinet/pnet_validator.py) class.

### Places and Transitions
Requirements:
* firing of a transition can take place only if the transition is valid, that is, the transition does not result in negative tokens in the consumed places. If the invoked transition is invalid, an exception must be raised.
* the state of the network is given by the tokens in each place. The state of the network must only be changed through firing valid transitions.
* transitions must consume and produce a positive integer amount of tokens from/for each place
* transitions can consume tokens without producing any tokens and vice-versa
* transitions must not refer to unknown places

Implementation:
The [__step](https://github.com/lhcnetop/petri_net/blob/01d95c711a1caea93d23533f70b522735d8e2670/petrinet/pnet.py#L55) method has a parameter to check for the validity of the transition. There is current the possibility to bypass this check to avoid redundant checks, as would be the case when running the [random_valid_step](https://github.com/lhcnetop/petri_net/blob/01d95c711a1caea93d23533f70b522735d8e2670/petrinet/pnet.py#L91) method. Currently, the code does not validate that the places have positive values after the transition was fired, this constitutes a future improvement.

The consistency of the definitions are checked right away in the constructor method.

* TRANSITIONS
* Transitions: the PNet class must implement a method to simulate a specific fired transition, as well as a method to simply run a random transition. The transition must respect the rule of firing only if all consumed places have the necessary amount of tokens for the transition. Otherwise, it should throw an exception.
* Internal consistency: when exposing the state of the network, the PNet must not pass a reference to its state, but rather, a deep copy. Thus preventing the user from modifying the PNet internal state without the use of a transition.

### Usability requirements
* Data: the class must provide functionality for the user to access the state of the net at each epoch, as well as the firing sequence.
* Simulations: the class must provide a simple function to simulate several steps with some transition firing function.
* Repeated use: the class must allow for an easy way to reset the PNet to its original state, that is, before any transition was fired.
* Customization: the class must allow for the use of a custom transition function, and run the simulation accordingly.
* The class must provide means for the user to execute a callback function at the end of each step, with access to a copy of the state of the network.


# Guide

## First steps
1. Clone the repo
2. (Optional) Create and activate a virtual environment (venv)
3. Run pip install requirements.txt
4. Run the tests using the commands: 
    4.1. python -m unittest tests/pnet_tests.py  -v
    4.2. python -m unittest tests/opnet_tests.py -v
5. Override the main.py file with your own code.

## Simulating a vanilla petri network and 

# References
1.  <a name="petrinets"></a>Carl Adam Petri and Wolfgang Reisig (2008) <a href="http://www.scholarpedia.org/article/Petri_net">Petri net</a>. <a href="http://www.scholarpedia.org/">Scholarpedia</a>, 3(4):6477.
2.  <a name="objectpetrinets"></a>Valk, Rüdiger. (2004). <a href="https://www.researchgate.net/publication/225899646_Object_Petri_Nets">Object Petri Nets</a>. 10.1007/978-3-540-27755-2_23. 

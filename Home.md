# Python Petri Nets analysis and simulation
## Project description <a id="project_description"></a>
### Scope
The project started with a perception of scarcity of FOSS available for simulating and analyzing Petri Networks, specially using python. The packages found were either proprietary, used a lot of legacy software or came with several other unwanted functionalities. Looking at the rich literature of Petri Networks and the simplicity of the idea, this felt like a gap that should be filled (also, I needed something that would be easy to tweak and play around for my research).
One feature that I sought to implement and wasn't needed per se, was the convertion between OPNs (**O**bject **P**etri **N**etworks) and common PNs (**P**etri **N**etworks). This was specific to my research as I was modelling things as OPNs, but would like to use the qualitative analysis techniques of PNs, so I needed something to convert them.
### Goals
* Simplicity: to provide a simple means to simulate and analyze Petri Networks<sup>[1](#petrinets)</sup>
 and Object Petri Networks<sup>[2](#objectpetrinets)</sup>.
* High test coverage: made with testing at each step, not TDD necessarily, but with tests made as part of the dev process, rather than as an afterthought
* Extensibility of network types: as well as OPNs, many other types of Petri Networks can be easily converted to plain PNs, this should be easy to do.
* Extensibility of firing rules: to simulate the Petri Network, it is necessary to add some dynamic, either a predefined firing sequence or some rule for choosing the next transition, this should be easy to do as well.

### Current limitations
For now, the project has the following limitations
* Qualitative analysis not implemented
* Rendering of the simulation not implemented
* It is easy enough now to add new network types, but it currently lacks better practice regarding OOP patterns
* The current code did not overly concerned itself with efficiency. Therefore, it is not aimed at very large simulations, though it can run reasonably well for networks with hundreds of places and transitions for thousands of steps.

## Target Audience<a id="targetaudience"></a>
This project was made for graduate researchers that use or need to use Petri Networks as a modelling framework for their work. It is assumed the researcher has a beginner to intermediate skill level in python programming.

## Scenarios
### Positive Scenario 1
We start with the scenario that gave rise to this project. A researcher in bioinformatics is tasked with finding differences in the modelling of mRNA translation as a single reactions vs. a more realistic model separating the initiation, elongation and termination steps, and also as modelling the elongation separating the aminoacylation reactions rather than a single step adding all aminoacids. He already showed that there are possible differences, but given different dynamics these differences may be irrelevant. So he needs to actually simulate these processes given some dynamic, he chooses a simple, yet reasonable random dynamic, such that each reaction/transition that is valid (that is, has the necessary reactants in enough quantity) fires with the same probability. The researcher needs a library that, given a easy to produce description of the network, can simulate it many times with the random firing rule, also, the code must allow for data collection so the findings can be illustrated by charts and statistics. Obviously the code must adhere to the PNet definitions of valid transitions and respect the allowed dynamics in the Petri Network framework.

### Positive Scenario 2
A researcher in software architecture, modeled a software architecture using microservices and a [coreography](https://camunda.com/blog/2023/02/orchestration-vs-choreography/) pattern for processing information with complex workflows. Knowing of Petri Nets and seeing that the information could be grouped into packets and therefore could be modeled with tokens, he decided to use Petri Nets as a modelling framework to analyze the information flow. On of the main objectives for this modelling is to know which transitions will fire more often as it will tell which microservices will be run the most and therefore it will give a hint to where to focus an optimization effort. The data stores will represent places, the transitions will be processing activities and the firing sequence will be random as the latencies are not controlled and irrelevant for the analysis, also the events are only interdependent by the definitions of the transitions. In this scenario, the researcher could come up with a json to represent the places and transitions, input it into this project and run a simulation. After that the researcher could retrieve the firing sequence and count which transitions were fired more often.


### Negative Scenario 1
A researcher in BioInformatics, wants to model the reactions occuring within a cell, each different molecule is a reactant and each transition is a reaction. Molecules are interdependent through reaction networks and it is reasonable to assume, reactions occur randomly. Knowing of Petri Nets, the researcher finds this project and creates a code to generate de PNet definition. The thing is, the definition is huge, when the researcher tries to simulate the petri network, the code gets stuck and each step takes a long time. The problem here is that the current project was not built for such huge simulations and a lot of optimization would be needed, probably in a lower level language or leveraging lower level libraries to achieve this simulation in reasonable time. Besides that, the current code does not take advantage of parallel processing, so GPUs and multiple cores will not help here. (This also constitutes one of possible improvements to the current project).

### Negative Scenario 2
A student had an idea to use this project to model and simulate a Petri Net. When running modelling the network, the student overlooked a transition and realized that he would need to have a "weird" transition, and therefore he decided to use the [handler](https://github.com/lhcnetop/petri_net/blob/626eab51a6cdae1b8f84a6e99b824619921413e2/petrinet/pnet.py#L140) parameter to look at the last transition fired and modify the places dict directly. He wrote the code and ran the simulation, only to find that the results were the same as he had before. What happened here is that the methods available to check the state of places in the PNet class, expose only a copy of dict, specifically to prevent silly mistakes when manipulating the dict. To achieve his goal, the student would need to change the code in the class to pass the dict by reference, therefore being able to modify the dict directly used by the PNet class for the simulation.



# Technical Documentation<a id='tech_docs'></a>
## Code philosophy<a id='code_philosophy'></a>
This project was developed with a few 'philosophies' in mind:
- [OOP](https://en.wikipedia.org/wiki/Object-oriented_programming) is a good way to organize and compose code
- Remember [SOLID](https://en.wikipedia.org/wiki/SOLID) as much as possible
- A class, variable or method name needs to be as descriptive as possible and as concise as possible. When in doubt, opt for clarity rather than conciseness.
- Comments should be there only to explain the why or explain some unintuitive choice, the what and how should be clear from variables and methods names'. With that being said, code doc is helpful and constitutes a future improvement. Some good thoughts regarding comments that are aligned with the project philosophy can be found [here](https://stackoverflow.blog/2021/12/23/best-practices-for-writing-code-comments/)

## Classes
The class diagram will be omitted as it is quite simple and clear from the folder structure of the project.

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
The [__step](https://github.com/lhcnetop/petri_net/blob/01d95c711a1caea93d23533f70b522735d8e2670/petrinet/pnet.py#L55) method has a parameter to check for the validity of the transition. There is current the possibility to bypass this check to avoid redundant checks, as would be the case when running the [random_valid_step](https://github.com/lhcnetop/petri_net/blob/01d95c711a1caea93d23533f70b522735d8e2670/petrinet/pnet.py#L91) method. Currently, the code does not validate that the places have positive values after the transition was fired, this constitutes a future improvement and can be found on issue [#2](https://github.com/lhcnetop/petri_net/issues/2).

The consistency of the definitions are checked right away in the constructor method. The consistency of the state is maintained during the simulation as only the [__step](https://github.com/lhcnetop/petri_net/blob/01d95c711a1caea93d23533f70b522735d8e2670/petrinet/pnet.py#L55) method can modify the internal dict (as this is python, this is not 100% true, but the exposed methods to access the dict expose only a copy of the dict).

### Usability
Requirements:
* Simulations: the class must provide a simple function to simulate several steps with some transition firing function.
* Data: the class must provide functionality for the user to access the state of the net at each epoch, as well as the firing sequence.
* Repeated use: the class must allow for an easy way to reset the PNet to its original state, that is, before any transition was fired.
* Customization: the class must allow for the use of a custom transition function, and run the simulation accordingly.

Implementation:
* The <a id='simulate_method'></a>[simulate](https://github.com/lhcnetop/petri_net/blob/626eab51a6cdae1b8f84a6e99b824619921413e2/petrinet/pnet.py#L140) method allows for easy simulation. 
* In the [simulate](#simulate_method), the handler parameter allows the user to access a copy of the PNet state at each epoch as well as the firing sequence up until that point, allowing for easy manipulation and accumulation of simulation data for further processing. 
* The [reset](https://github.com/lhcnetop/petri_net/blob/626eab51a6cdae1b8f84a6e99b824619921413e2/petrinet/pnet.py#L19) method allows for easy reuse of the same network definition, without the need to instantiate a new object.
* The [custom_valid_step](https://github.com/lhcnetop/petri_net/blob/626eab51a6cdae1b8f84a6e99b824619921413e2/petrinet/pnet.py#L105) allows the user to implement different step logic while maintaining step consistency.

# Usage Guide

## First steps
1. Clone the repo
2. (Optional) Create and activate a virtual environment (venv)
3. Run pip install requirements.txt
4. Run the tests using the commands: `python -m unittest tests/pnet_tests.py  -v`     `python -m unittest tests/opnet_tests.py -v`
5. Override the main.py file with your own code.

## Simulating a vanilla petri network
1. Make sure you ran the steps above.
2. Generate the json for your Petri Network, either manually or programatically. You can use the native python library `import json`. A sample code to generate the json definition of an MRNA network based on the aminoacid chain can be found in [mrna2pnet](https://github.com/lhcnetop/petri_net/blob/main/mrna/mrna2pnet.py).
3. (Optional) Save the json file for later use.
4. In the main.py file, import the json definition to a python dict and pass it to the PNet class builder `PNet(dict_input)`.
5. Call the PNet `simulate` method with the desired parameters
6. (Optional) to capture the state of the network at each step, pass in the `simulate` method a handler function to process the state of the network at each step.
7. (Optional) If you need to run the simulation again, from the same starting state, call the `reset` method.
8. After you ran the needed simulations, gather the data and use it with your preferred data analysis libraries.

The use case for mRNA is currently located in the [dummy_mrna](https://github.com/lhcnetop/petri_net/tree/72dcdfa9ce82629a769d31a2b10fa5435155b402/dummy_mrna) folder.

# How to extend
## Process
Anyone is more than welcome to extend the current code, but it is important to adhere to certain principals:
1. Read the [project description](#project_description) and make sure what you want to add is within scope.
2. Read the [technical documentation](#tech_docs), specially the [code philosophy](#code_philosophy) section
3. Remember to isolate the changes if you would like to add a lot of functionality. Break it into smaller functional blocks whenever possible.
4. Create a branch for your development, name it properly with the functionality you want to implement.
5. Make sure to implement the code you need adhering to these principles
6. Remember to implement tests to your code and add them to the test suite
7. Create the pull request
8. Interact with the maintainers to sort any unfulfilled requirements, if you followed this guide, there won't probably be any issues and the pull request will be merged.

## How to create another PNet class
The [OPNet](https://github.com/lhcnetop/petri_net/blob/626eab51a6cdae1b8f84a6e99b824619921413e2/object_petrinet/opnet.py) was developed in this fashion.
1. Create a folder for your new PNet type.
2. Decide if your special PNet can be represented by a vanilla PNet with some adaptation.
3. Decide if the adaptation is in the dynamic or the description
4. If it requires an adaptation in the description, create the json schema with the desired syntax for describing the special PNet, then create an adapter responsible for validating your special PNet description and outputting an equivalent vanilla PNet valid description (test it against the PNet Validator)
5. Create a wrapper class providing access methods that are significant for your PNet type. As an example, on a OPNet, to access the place value using the composite name of the Sub PNet AND the place name (as in the method [get_adapted_pnet_place_name](https://github.com/lhcnetop/petri_net/blob/626eab51a6cdae1b8f84a6e99b824619921413e2/object_petrinet/opnet2pnet.py#L63)) would be weird, so it is preferrable to write a method to access the tokens in a place that is clearer for the type you intend to implement as you can find in the method [get_place_tokens](https://github.com/lhcnetop/petri_net/blob/626eab51a6cdae1b8f84a6e99b824619921413e2/object_petrinet/opnet.py#L12).
6. If it requires an adaptation in the dynamic you can create a function and use the [custom_valid_step](https://github.com/lhcnetop/petri_net/blob/626eab51a6cdae1b8f84a6e99b824619921413e2/petrinet/pnet.py#L105) to run it.

## What to contribute?
If you would like to contribute, but do not have a specific new feature in mind, check the [Issues](https://github.com/lhcnetop/petri_net/issues) and [Projects](https://github.com/lhcnetop/petri_net/projects?query=is%3Aopen) pages.



# References
1.  <a name="petrinets"></a>Carl Adam Petri and Wolfgang Reisig (2008) <a href="http://www.scholarpedia.org/article/Petri_net">Petri net</a>. <a href="http://www.scholarpedia.org/">Scholarpedia</a>, 3(4):6477.
2.  <a name="objectpetrinets"></a>Valk, Rüdiger. (2004). <a href="https://www.researchgate.net/publication/225899646_Object_Petri_Nets">Object Petri Nets</a>. 10.1007/978-3-540-27755-2_23. 
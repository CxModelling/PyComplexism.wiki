### Models in Complexism
Complexism deals only with dynamic simulation models, so models mentioned with any prefix imply this sort. 

#### Agent-based model, ABM
Models simulate dynamics of a group of computational agents. Agents have their specific attributes and actions, and they can interact with each other. The category includes alias of Agent-Based Models, Multi-Agent Models, Actor-Based Models, Cellular Automaton and Discrete-Event Simulation. 


#### Equation-based model, EBM
Models simulate dynamics via mathematical iteration. The category has (ordinary, partial, stochastic) differential equation models and Chaos models.    

#### State-space model
Models describe dynamics by states and transitions among states. In Complexism, SSM does not exist in Complexism alone but with EBM or ABM.

#### Multi-model, MM
Models contain more than one dynamic models. 

#### Hybrid model
Multi-Models have more than one paradigms of dynamic models. 

### Intra Models
#### Event:
An entry with what to do and related information. All dynamics in models are driven by events. 

#### Time to event, TTE:
The time to execute an event. 

#### Dynamic Core, DC:
An object assisting model to assign events and TTEs.

#### Environment, Parameter Core, PC: 
A dictionary or a ParameterCore object storing parameters.

### Inter Models
When doing multi-models, Complexism deploys sub-models in a tree structure. 

#### Parent, child, ancestor, descendant and sibling models
Following the tree data structure, Complexism uses the same referring system to locate related models.
Given a model M:
- Parent: a model which M nests within.
- Child: models nested by M, and it usually under the control of M.
- Ancestor: a parent and the parent of any antecedent model. 
- Descendant: children models and descended models
- Sibling: models have a common parent. 

#### Leaf and branch models
- Leaf: models without children
- Branch: models with children. 

#### Message
- Request: message to pass upwardly through all ancestors and reach simulator finally. 
- Disclosure: message to spread all models in a system but their descendant.
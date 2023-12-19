# Structure of an Agent
## What is an agent?

## Specification and Runtime Code
#### Implementation
The executable part, or the implementation of an agent, consists of the program logic and methods responsible for its operations. For example, the `HelloWorld` agent provided as an example in the Eidos platform is a simple implementation of an agent, which greets the user with a "Hello World" message:

```python
# HelloWorld.py
from eidos.agent.agent import register_program

class HelloWorld:
    @register_program()
    async def return_string(self, name: str) -> str:
        return f"Hello, World {name}!"
```

This `HelloWorld` implementation showcases how an agent can execute its tasks and respond to user inputs.

#### Specification
Specifications are defined in the Eidos SDK as classes that inherit from `Specable[<some class>]`, allowing for configurable parameters to be set at deployment time. These specification classes are fundamental for tuning the agent's behavior and defining the structure of its interaction with external systems.

A specification can be as simple as extending the `AgentSpec` class for agents that need additional configuration parameters. These parameters are declared within this class, as shown in the `GenericAgentSpec` example from the Eidos SDK:

```python
# generic_agent.py
from eidos.system.reference_model import Specable
from pydantic import BaseModel, Field
from eidos.agent.agent import AgentSpec

class GenericAgentSpec(AgentSpec):
    description: str = Field(description="A brief description of the agent.")
    # ... additional parameters and validators
```

The `GenericAgent` represents a standard agent with configurable input and output schemas, showcasing a more complex agent specification:

```python
# generic_agent.py
from eidos.agent.agent import Agent, register_program
from eidos.system.reference_model import Specable

class GenericAgent(Agent, Specable[GenericAgentSpec]):
    @register_program(...)
    async def question(self, process_id, **kwargs) -> AgentState[Any]:
        # Implementation logic using the specification parameters
        # ...
        return AgentState(name="idle", data=response)
```

In YAML files under examples, specifications manifest as configuration declarations that underpin the deployment of agents, outlining how an agent's properties should be construed. Here is a hypothetical YAML snippet for configuring a `GenericAgent`:

```yaml
# generic_agent.yaml
description: "An agent that answers questions with a text response."
system_prompt: "System: {{body.prompt}}"
user_prompt: "User: {{body.prompt}}"
input_schema:
  prompt: { type: "string", description: "The question prompt from a user." }
output_schema: "str"
files: "disable"
```

Remarkably, there are agents that may operate without a CPU component—such as the `HelloWorld` agent, which demonstrates foundational agent functionality devoid of interactions with an LLM:

```python
# HelloWorld.py
class HelloWorld:
    @register_program()
    async def execute(self, name: str) -> str:
        return f"Hello, World {name}!"
```

#### Agent without a CPU
An agent may not necessitate a CPU component if it does not require communication with an LLM, such as the `HelloWorld` agent. Here is its simple implementation:

```python
# HelloWorld.py
from pydantic import BaseModel

class IdleStateRepresentation(BaseModel):
    welcome_message: str

class HelloWorld:
    async def return_string(self, name: str) -> IdleStateRepresentation:
        return IdleStateRepresentation(welcome_message=f"Hello, World {name}!")
```

In conclusion, specification classes in the SDK empower agents with adaptability and versatility by defining their configurable parameters, whereas the implementation embodies the logic that executes during runtime to fulfill specified actions.
   - **Uniform Schema Approach**
     - Emphasize the significance of input and output schemas for interoperability.
   - **Configuration Parameters**
     - Explain the role of diverse configuration parameters in defining an agent's capabilities and identity.
   - **Lifecycle of an AgentProgram**
     - Describe the transient nature and execution lifecycle of an Agent, with a focus on state management implications.

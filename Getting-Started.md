## Goals
This document serves as a hands-on overview of different features within EidOS.

## Prerequisites

* [Quickstart](https://github.com/eidolon-ai/eidOS/wiki/Quickstart): This doc assumes some level of familiarity with EidOS. The quickstart guide is a great place to start

## 1. Agent Communication

EidOS simplifies agent-to-agent communication with a built-in mechanism enabling seamless interaction between agents. In the example below we will reuse the `hello_world` agent from our quickstart guide, and create a second `qa` agent who will interface with the hello world agent.

**hello_world_agent.yaml**
```yaml
apiVersion: eidolon/v1
kind: GenericAgent
metadata:
  name: hello_world

spec:
  description: "This is an example of a generic agent which greets people by name."
  system_prompt: "You are a friendly greeter who greets people by name while using emojis"
  user_prompt: "Hi, my name is {{name}}"
  input_schema:
    name:
      type: string
      description: The caller's name
```

**qa_agent.yaml**
```yaml
apiVersion: eidolon/v1
kind: GenericAgent
metadata:
  name: qa

spec:
  description: "This is a qa agent responsible for making sure the hello_agent is functioning properly"
  agent_refs: ["hello_world"]
  system_prompt: >-
    You are a qa agent who is responsible for testing your tools. When asked to test 
    a tool, you will call all methods related to the tool with reasonable inputs and 
    determine if they are operating in a justifiable manner. When you have performed 
    all your tests, respond with "Error: {description}" if there is an issue, otherwise 
    return "Success: [{test1 description, {test2 description}, ...}]"
  user_prompt: "Test the hello_world agent"
```

Now if you run your machine and hit the "question" endpoint on your qa agent, in the machine logs you should notice that there will be log lines for the hello_world agent. Your qa agent is now able to communicate with the hello_world agent! 🎉

## 2. Custom Agents

### 2.1 Code Programs
With EidOS, you can customize your agents by defining their implementation and referencing it in a YAML file.

**hello_world.py**
```python
from typing import Annotated
from fastapi import Body
from eidos_sdk.agent.agent import register_program


class HelloWorld:
    @register_program()
    async def execute(self, name: Annotated[str, Body(description="Your name", embed=True)]) -> str:
        """
        I greet people with a smile!
        """
        return f"Hello {name}!👋😀"
```

**hello_world_agent.yaml**
```yaml
apiVersion: eidolon/v1
kind: Agent
metadata:
  name: hello_world

implementation: "eidolon_examples.getting_started.2_custom_agents.hello_world.HelloWorld"
```

**Note**: Place `custom_agent.py` in the project's source files, and `custom_agent.yaml` in a "resources" directory. When you start the server, you will need to target the "resources" directory

**Example File Structure**:
```
getting_started/
│
├── resources/
│   ├── hello_world_agent.yaml
│   └── qa_agent.yaml
│
├── getting_started/
|   ├── __init__.py
|   └── hello_world.py
│
└── pyproject.toml
```

The python class should look very similar to a [FastAPI endpoint](https://fastapi.tiangolo.com/tutorial/first-steps/). That is all it is. You can transparently use FastAPI types and annotations to define the contract for your program. You will get the swagger ui and validation under the covers for free. This can be dynamically defined through the program or action registration decorator as well.

### 2.2 Changing State and Follow Up Actions
To manage the agent's state, return an `AgentState` object with the desired state and register actions to operate on it.

**hello_world.py**
```python
from typing import Annotated
from fastapi import Body
from eidos_sdk.agent.agent import register_program, register_action, AgentState


class HelloWorld:
    @register_program()
    async def enter(self, name: Annotated[str, Body(description="Your name", embed=True)]) -> AgentState[str]:
        """
        I greet people with a smile!
        """
        return AgentState(name="shopping", data=f"Hello {name}!👋😀")

    @register_action("shopping")
    async def exit(self) -> str:
        """
        I say goodbye to people with a smile!
        """
        return "Goodbye! Don't forget your coat!👋🧥☃️😀"
```

Now if you hit the `enter` endpoint, you will notice that the returned state is "shopping" instead of "terminated". You will also see that there is a follow up action `exit` available.

**Note**: Actions can operate on multiple states.

### 2.3 Agent Programs
To enable LLM requests, extend your `CustomAgent` class from `Agent`, giving it access to a CPU.

- **Updated Python File**: Now extends `Agent`

### 2.4 Configuration
Make your agent a "Specable" object for customizable configurations, referenced in the YAML file.

- **Updated Python File**: Implementing "Specable"
- **Updated YAML File**: Configuration details

## 3. Pluggable Resources

### 3.1 Including Pluggable References in Configuration
Agents can include pluggable references to various components like CPUs. Let's add a custom `LogicUnit`.

- **Python File**: Implementing `LogicUnit`
- **Updated YAML File**: New CPU reference

### 3.2 Named References
Avoid redundancy by using named resources for components like `LogicUnit` or `CPU`.

- **Logic Unit YAML**
- **CPU YAML**
- **Updated agent1.yaml**
- **Updated agent2.yaml**

## 4. Defining a Machine

Customize the server's machine by defining a "Machine" resource.

**Note**: Match the resource name with the flag used when starting the server. If unspecified, it defaults to "DEFAULT".

---

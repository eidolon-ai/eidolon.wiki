## 1. Agent Communication

EidOS simplifies agent-to-agent communication with a built-in mechanism enabling seamless interaction between agents.

### Configuration Files
- **agent1.yaml** and **agent2.yaml**
- **Content**: `todo`

## 2. Custom Agents

### 2.1 Code Programs
With EidOS, you can customize your agents by defining their implementation and referencing it in a YAML file.

- **Python File**: `custom_agent.py` (Content: `TODO`)
- **YAML File**: `custom_agent.yaml` (Content: `TODO`)

**Note**: Place `custom_agent.py` in the project's source files directory, and `custom_agent.yaml` in a "resources" directory.

**Example File Structure**:
```
getting_started/
│
├── resources/
│   └── custom_agent.yaml
│
├── getting_started/
|   ├── __init__.py
|   └── custom_agent.py
│
└── pyproject.toml
```

### 2.2 Changing State
To manage the agent's state, return an `AgentState` object with the desired state and register actions to operate on it.

- **Updated Python File**: Reflecting state and actions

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

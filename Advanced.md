EidolonOS

# Overview

LLM Agents have been shown capable of solving a wide variety of tasks. For example, in the paper [“Generative Agents: Interactive Simulacra of Human Behavior”](https://arxiv.org/abs/2304.03442) a group of LLM agents were set up to mimic a town in the style of the video game “The SIMS”. In the paper [“Ghost in the Minecraft: Generally Capable Agents for Open-World Environments via Large Language Models with Text-based Knowledge and Memory”](https://arxiv.org/abs/2305.17144) a series of generally capable agents were prompted to find and craft items in the Minecraft world using a series of actions and rewards for those actions. Finally in the paper [“VOYAGER: An Open-Ended Embodied Agent with Large Language Models”](https://arxiv.org/abs/2305.16291) a group of LLMs work in concert to learn new code and dynamically update their prompting strategies as they explore a Minecraft world.

Each of these papers implement their own framework to run, manage, and evaluate the multiple agents running in these systems. They each have their own way to record memories, their own way to abstract the LLM, and their own way to manage the agent runtime environment.

We propose a new system, *EidolonOS*, that introduces a series of abstractions for single or multi-agent systems.

# Goals

1. **Lorem ipsum dolor sit amet:** Duis autem vel eum iriure dolor in hendrerit in vulputate velit esse molestie consequat, vel illum dolore eu feugiat nulla facilisis at vero eros et accumsan.
2. **Sed diam nonummy nibh euismod:** Nam liber tempor cum soluta nobis eleifend option congue nihil imperdiet doming id quod mazim placerat facer possim assum. 

# What is an Agent?

## Definition of an Agent

*An LLM agent is an AI system that goes beyond simple text production. It uses a large language model (LLM) as its central computational engine, allowing it to carry on conversations, do tasks, reason, and display a degree of autonomy.*

In fact a software agent, in general terms, is:

*A computer program that acts for a user or another program in a relationship of agency.*

In this context, an agent can be either. In the most general sense, an agent is a software agent. That agent can be backed by code, a **CodeAgent**, or by an LLM, a **LLMAgent**. LLMAgent “thought” loops can be hardcoded, that is they operate with the LLM in a rule-based system, or be autonomous, an **AutonomousAgent**.

An Autonomous agent is a **loosely coupled program that performs a specific task**. An agent can act in concert with other agents, in a relationship of agency, to perform a more complex task. An agent might assume an overseer role for another agent, e.g. a QA agent or a manager agent, it could be a planning agent, or it could just be a skilled worker agent that performs a single task.

## Anatomy of an Agent

Recent papers have proposed a basic architecture for an autonomous agent. [“Cognitive Architectures for Language Agents”](https://arxiv.org/abs/2309.02427) proposes the following structure for an agent:

<img src="./assets/repnvx.png" alt="img" style="zoom:50%;" />

In this paper the author places the LLM at the center of the agent “program”. The LLM, in fact, becomes a type of **CPU** for the agent. The author also lays out a memory structure the agent can use to store “episodes”, “semantic thoughts”, and procedures, like the agent plan / code, etc… 

In the paper [“MEMGPT: TOWARDS LLMS AS OPERATING SYSTEMS”](https://arxiv.org/abs/2310.08560), the authors propose the following agent structure:

<img src="./assets/re93zs.png" alt="img" style="zoom:50%;" />

This paper introduces a concept of an **AgentOS** and relates an agent, again, to a computer program where the LLM is like the CPU of the agent. This paper further breaks down memory into components similar to classic program memory.

And finally, in the paper [“AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation”](https://arxiv.org/abs/2308.08155), the authors describe a single node research system that encapsulates multiple agents working together to solve a single problem.

Each of these frameworks lay out a common architecture for an agent that is very similar to the Von Neumann architecture we use today in modern computing. Of course computing has come a long way since 1945. We now regularly use more modern operating systems, we use distributed computing, and the way we store and process data is mature.

In the following sections we will describe our definition of a runtime environment for agents. We will introduce the concept of the **AgentCPU**, the processing unit for agents, an **AgentProgram**, an executable describing the runtime environment for agents; the **AgentOS**, the operating environment for AgentPrograms; and the **AgentMachine**, a specification for a “virtual machine” for agents that runs multiple AgentPrograms on the Agent OS. 



# Agent Framework

Agents need an operating environment that provides the necessary components to work autonomously but that environment also needs to provide enough flexibility to support the rapid changes occurring in the agent space. Therefore, choosing the right level of abstraction becomes key.

As defined above, an agent is defined as:

*A computer program that acts for a user or another program in a relationship of agency.*

This is a vague definition but does capture the essence of the requirements. To put this another way, an agent (or as defined here an **AgentProcess**) is nothing more than a program that provides for another process, or human, or relies on another process. By definition this puts inter-agent communication at the forefront of any agent architecture.

Furthermore, an autonomous agent is defined as:

*An LLM agent is an AI system that goes beyond simple text production. It uses a large language model (LLM) as its central computational engine, allowing it to carry on conversations, do tasks, reason, and display a degree of autonomy.*

Put another way, agents that use an LLM to provide any amount of autonomous behavior need some basic features to operate. These include an LLM, some mechanism to store and retrieve memories, and a basic mechanism to interact with the environment around them.

In the following chapters we provide definitions of an agent execution environment that is flexible enough to grow with the changing agent landscape, simple enough to learn in a day, and scalable enough to support thousands of interoperating agents.

## 

## Agent Machine

<img src="./assets/AgentMachine.png" alt="img" style="zoom:50%;" />

An **AgentMachine** is the base execution environment for one or more agents. An AgentMachine is analogous to a virtual machine in that it provides a base set of features needed to run an **AgentProgram** including an operating system, a memory subsystem, and an IO system to provide agency and communicate with the outside world. The AgentMachine is the virtual environment in which agents run.

An AgentMachine is designed to run in any number of physical environments. For example, an AgentMachine can run as a single process on a local computer, it can run in a multi-host environment like kubernetes, or it can run as a collection of serverless functions in a hosted environment. 

At the heart of the AgentMachine is the **AgentCPU**. The agent CPU is responsible for executing an **AgentProgram** using an LLM. The AgentCPU is designed as a series of **ExecutionUnits** coordinated by the CPU. The ExecutionUnits are designed to be pluggable at configuration time making the AgentCPU highly customizable.

Of course none of these things would be possible without coordination. The **AgentOS** provides the base runtime environment to run AgentPrograms providing process management, memory management, and IO for these programs.

An **AgentProgram** is the base executable in the operating system. An agent program contains the “bits” that are to be executed on the machine. AgentPrograms can range from executable python code all the way to completely autonomous agents specified only by text.

An instantiation of an AgentProgram is an **Agent**. At runtime, the Agent is what other agents, or humans, communicate with.

All communication with an Agent is asynchronous in nature and any AgentProgram that is written must abide by this basic rule. The AgentOS provides a yield mechanism so that the current state of an Agent can be serialized and stored in memory.

Agents have a very simple I/O interface. An Agent can have one or more entry points, defined by the AgentProgram. The interface to an entrypoint is a body, defined by JSON schema, and one or more optional files. The response of an Agent is also defined by JSON schema.

Agents are registered on an AgentMachine as REST endpoints making them easily accessible by other Agents.

The AgentMachine provides for a pluggable **Memory** architecture. Memory in the AgentOS comes in three forms, **Files, Symbolic Memory** and **Similarity Memory**. Symbolic memory allows for the storage of any JSON document by key. Similarity Memory allows for storage of JSON documents by embedded keys. Finally file storage is used for multi-modal prompt storage. The duality of symbolic and similarity memory gives allowance for a large number of neuron-like memory mechanisms.

In the following sections we will go into detail about each of these topics.

## AgentCPU

<img src="./assets/AgentCPU.png" alt="img" style="zoom:50%;" />

At the heart of the AgentMachine is the **AgentCPU**. The AgentCPU is a fully customizable processor that handles all autonomous processing for an agent. For example, the main logic of the CPU can be customized for a particular LLM, the MemoryUnit can be configured to fetch memories on demand by the LLM through LogicUnits, and LogicUnits can be implemented to give additional “actions” to the LLM. 

Just like a standard CPU is organized into discrete components , the AgentCPU organizes work into components called **ProcessingUnits**. There are 4 different types of ProcessingUnits in the AgentCPU, an **I/O Unit**, zero or more **LogicUnits**, a **MemoryUnit**, and the **LLMUnit**. All communication between ProcessingUnits is synchronized by the CPU allowing for style of message passing.

The **I/O Unit** is responsible for translating the incoming request into messages the CPU and its processing units can understand. For example, the incoming message might have binary data. The I/O Unit will store that information out to the file memory and replace the binary with the UUID of the file.

The **LLMUnit** is responsible for all LLM communications. It is a pluggable abstraction for any LLM. The primary job of the LLMUnit is to translate a standardized request for the LLM (in the form of a list of prompt messages) into one or more responses from the LLM. The LLMUnit is responsible for all parsing of the response, retries, graceful failures, etc… The LLMUnit is also responsible for parsing tool call requests from the LLM.

Of course the processor needs some way to store information about a conversation. A basic memory subsystem is supplied by the AgentMachine; however, specifics about how that memory is accessed needs an encapsulation. This memory encapsulation is handled by the **MemoryUnit**. For example, one implementation of a MemoryUnit would be MemGPT solution proposed in the paper [“MEMGPT: Towards LLMS as Operating Systems”](https://arxiv.org/abs/2310.08560). 

Outside of control and memory access, an AgentProgram might need to expose logic the LLM can execute. Historically this has been known as “function calls” or “tools” for the LLM. These “tools” are called **LogicUnit**s in this system. A LogicUnit provides basic functionality to the LLM to execute an action or perform some other function. Communication with other Agents is implemented as a LogicUnit in the CPU allowing for the CPU to communicate with other Agents seamlessly.

Coordination between all ProcessingUnits is done by the CPU making it extremely easy to design other “CPU types” that may be invented. In fact, communication with OpenAI assistants is done as a separate CPU implementation.

In summary, the **AgentCPU** is the heart of an **AgentProgram** running on an **AgentMachine**. Every component of the AgentCPU is pluggable and customizable. The components on an AgentCPU are called **ProcessingUnits** of which there are 4 different types, an **I/O processing unit**, zero or more **LogicUnits**, a **MemoryUnit**, and the **LLMUnit**. All communication between units is coordinated by the CPU.



## Agent Program

<img src="./assets/AgentProgram.png" alt="img" style="zoom:50%;" />

The **Agent** is the executable of an AgentMachine. It contains the specification and code that will run to perform the action(s) of the agent. As you can see, the definition of an Agent is very similar to a resource in kubernetes. 

There are two parts to an Agent, the code that makes up the runtime of the Agent and a specification for the agent. In this example we are running the **GenericAgent** with the “GPT-4_w-memory” cpu. The GenericAgent is a basic autonomous agent that executes messages against a defined CPU. We also define an input schema containing a single parameter called “instruction”, an output schema of a string, and we have specified various configuration parameters in the spec defining our description, so other agents know what we do, the other agents we can communicate with, and the system and user prompt.

The main code for an agent can be thought of as a layer cake. The bottom layer is a low level API that allows for raw Python code to execute as an agent. Built on that layer are implementations that provide more interesting behavior like an AutonomousAgent, TreeOfThoughts agent, etc…

The life cycle of an AgentProgram is one call to the program. A “conversation” can last more than one execution life cycle of a program; however, the program is only resident for the execution life cycle. Therefore, all state needed for a conversation lifecycle must be stored in the provided AgentMemory and not local to the running python executable as the executable is not guaranteed to last more than one execution cycle.

**<TODO: Describe more once the IMPL is done>**

## Memory

<img src="./assets/Memory.png" alt="img" style="zoom:50%;" />

**AgentMemory** is used to store information needed when running an agent. The memory system stores information ranging from the prompt for an AgentProgram to intermediate events used in each “turn” of an agent conversation to semantic and symbolic consolidated memories and thoughts for an AutonomousAgent.

There are three interfaces on the AgentMemory, one for storing symbolic information, think documents in a document store addressable by a key or query, another for storing semantic or document information addressable by a similarity search using an embedding, and finally one for storing files, useful for processing multi-modal input like images and sound.

AgentMemory is pluggable allowing for separate implementations for the symbolic memory and similarity memory. The implementation for each could be anything ranging from using mongo for both through using a simple json doc store on a file system and implementing searching yourself.

## AgentOS

The **AgentOS** provides the base runtime environment to run AgentPrograms providing process management, memory management, and IO for these programs.

Every AgentProgram running in the AgentOS is asynchronous by nature, that is it has a single input, represented as a remote function call, and a single result, again represented as a remote function call. This implies that “process management” for the OS behaves more like a registry and scheduler than a process manager.

AgentPrograms are “registered” with the AgentOS. The AgentOS is responsible for maintaining the registry of AgentPrograms running on the AgentMachine and publishing access to each program on the DataBus. AgentPrograms registered on the DataBus become available to other programs running on the same machine as well as to other AgentMachines running in the same cluster. The process of registering a program on the DataBus of a machine produces a new “topic” on the DataBus that will get routed to that program. You can think of the topic as a local URL for programs running on the same AgentMachine or full URLs for programs running on a different AgentMachine.

Requests on the DataBus of an AgentMachine are made to a “topic” activated by the AgentOS. When a message is published to a topic, the AgentOS will “create a new instance” of the AgentProgram. This new instance is called an **AgentProcess.**

 An AgentProcess can be thought of as a serverless-function that is activated when a new request arrives. The lifetime of the AgentProcess is the lifetime of the request and ends with one of two results, a response to the message or an error response. The AgentOS provides guarantees that either of these two things will occur.

The AgentOS provides access to one or more memory modules registered on the AgentMachine. The memory modules are crucial to the execution of an AgentProgram as each program is completely stateless. Memory is available to any process running on the machine through the AgentOS SDK.

**<TODO: do we want to offer some sort of memory management? I.e. marking memory as “reclaimable” and having the OS delete it in a garbage collection sweep.>**

## Conversations

We have seen how an individual message is processed by the AgentOS and executed by an AgentProgram, but how does a long-running process, like a conversation, actually work?

Conversations between two agents can be quite complex. For example, during the lifetime of the conversation the interface between the two agents can change or, after the initial message, there may be multiple ways an agent can ask for additional information.

Consider a conversation between a worker and its manager. A worker may be asked to work on a specific task and have the fallback to “Ask your manager if you run into trouble answering the question”. A real use case for this would be a worker running on an inferior, cheaper LLM while the manager runs on a more complete LLM. The initial ask of the manager would be a generic interface for the worker agent to ask questions. Once the worker asks a question, the manager could need to ask follow up questions from the worker. In this case the **state** of the manager changes from the initial conversation to a state of **“I need more information”**.

To solve this problem we model the life cycle of a conversation as a state machine. All agents start in the “**initial”** state when a conversation is initiated and the end of a conversation is represented by the **“terminal”** state. No more questions can be asked using the same request_id once the conversation transitions into the terminal state. Consider the following simple example of a simple agent:

![img](https://lh7-us.googleusercontent.com/h3hOHj33jctEP--gGMnyKZP7DThkDQTUTHt5AKMwZPg5SMD20TwbIYu0UlCtyCgHJWL6_rgi_a-c9vZyXw9H3zXgRrnVd5EK9Nv2xU0IHMbJjzvE00zJ8PBOMIxU_F12vMLeAx6bM-iojj3SkH2BZS0)

The agent starts in the “Initial” state and can either stay in this state (for example a chatbot) or end the conversation in the terminal state.

Every state has an input schema and every state transition has an output schema and one or more states it can transition to. In the example, the state transitions might be:

{
 “state_name”: “Initial”,
 “input_schema: {
  “question”: “The question to ask”
 }
 “transitions_to”: [
  {
   “state_name”: “Initial”,
   “answer”: “The answer to the question”
  },
  {
   “state_name”: “__terminal__”,
   “answer”: “The final answer”
  }
 ]
}

Where __terminal__ is the special builtin name for the terminal state.

Other agent types may have much more complex state transitions. For example, consider the worker / manager example above. The viewpoint of the manager could be represented by the following states:

![img](https://lh7-us.googleusercontent.com/4R7p1ywWJASiEnJmWBO1Zf2EDBj3cKUTrDWrL-_PugcJFehggLxgIjYSSp9Iz_kb9bYgyBnHGQZylwSQhaM4sb3C83ap_cPTvgil9X69Ed675vOy3iqSATyPwxlFFAjTnoKrRamWO2X6sdXFYyoDUhc)

The manager starts in the AskForHelp state, happily ready to answer questions for its workers. Once a worker asks a question, the manager can either answer the question or ask for more information. In order to ask for more information, the worker will transition into the “MoreInfo” state.This transition in state signals the worker that the manager needs more information to answer the question in two ways.

1. The response from the worker would be “I need more information”
2. The input schema for the manager would change also signaling that the worker call is different.

Using the input state machine in this way creates a very powerful mechanism for rich, multi-faceted conversations.

# Agent Operating Environment

## Machine Communication

The agent machine is an http server. Requests to the machine come in as a http request to a particular program (.../qa). These requests will contain a program specific body (usually json with arguments) and return a conversation id. GET requests can be made to the program’s conversation id to retrieve the response. Optionally, callers may provide a callback url to be notified on state change.

Some programs will allow/require additional information in a conversation via subsequent requests. Programs are responsible for defining their states and what payload is accepted at each state. Callers are responsible for understanding this state machine and being able to manipulate it.

## Program Communication

Agent programs will call other programs via http request handled by the file server. This prevents accidental manipulation of program state and simplifies the complexity of an agent machine. System administrators can define network restrictions to lock down external access to particular programs.

Programs calling other programs will do so via http request with a registered callback url containing a locally defined **request_id** to connect the responses. When receiving a response, a program can choose to engage with the response state machine or continue processing other information.

## Tracing

Tracing call chains across the network of agent calls will be done using the standard W3C Trace Context specification. 

The **‘traceparent**’ header will store trace information about a call chain per the specification. 

Initial requests entering the system will be assigned a new trace-id. Typically this request will come from a human initiating the request or an automated process initiating the request. This trace-id will be assigned by the AgentOS for all internal calls not containing the **‘traceparent**’ HTTP header. This header contains essential information needed to trace a transaction through systems that are designed to be traced. It includes:

- version: The version of the traceparent header format.
- trace-id: A unique identifier for the whole trace. It represents the entire trace tree and remains constant as it propagates across services.
- parent-id: A unique identifier for a span. This represents the caller of the current service and changes with each hop.
- flags: These control behaviors such as sampling and other preferences.

The traceparent header looks like this: traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01

The full path of a multi-call chain in a distributed tracing system is represented by a combination of the trace-id, which remains constant across the entire path, and a series of span-ids, which change with each call or operation in the chain.

Here’s how it works:

1. **Initial Request**: The process begins when a client sends a request to the first service. This service generates a trace-id, which uniquely identifies the entire transaction, and also generates a span-id, which represents the specific operation or call within that service.
2. **Traceparent Header**: The traceparent header is created with the trace-id and the span-id. This header will be passed along with the HTTP request to the next service.
3. **Propagation**: When the first service calls a second service, it includes the traceparent header. The second service then extracts the trace-id from the traceparent header to maintain the overall transaction identity.
4. **Child Spans**: The second service generates its own span-id for the operation it performs. This new span-id becomes the parent-id for any subsequent calls it makes, and a new traceparent header is created or updated with this span-id.
5. **Trace Chain**: This process continues with each subsequent call in the multi-call chain. Every service along the way extracts the trace-id, maintains it, and generates a new span-id for its own operation, which it passes along to any services it calls.
6. **Tracestate Header**: The tracestate header can also be included to provide additional vendor-specific trace information. It can be updated with additional context from each service, providing a detailed state of the trace as it propagates.
7. **End-to-End Path Representation**: The end-to-end path of the call chain is represented by the trace-id and the series of span-ids generated at each step. A tracing system or a tool can reconstruct the path by correlating these ids, showing the relationship and hierarchy of calls that constitute the full transaction.

The trace and span identifiers are used by distributed tracing tools to reconstruct the entire path of the transaction through a visualization of the trace. You can see each service the request has passed through, how long it took, and in which order the services were called. This full path representation is crucial for debugging, performance monitoring, and understanding the behavior of distributed systems.

## Agent I/O

Programs can define their own I/O unit, but most will use json input and output with a well defined contract. Custom i/o units can support other http content types (ie, file upload) or validation rules (ie, strict vs lazy arguments).

## Logic Units

Logic Units are packaged with the agent container, called locally only. They have all of the other freedoms of agents including calling other agents, calling other logic units, and yielding. They are python functions with a well defined contract including a framework object and function-specific arguments. Logic Units themselves may also be pluggable and rely on the existence of other named logic units following an expected interface.

## Control Unit

The control unit is a function which defines the contract for a program. Like a logic unit, it can make llm calls, calls to agents, logic_units, and yield. Unlike logic units, there will only be one control unit and it cannot be referenced via the interface. To expand the functionality of the built in control unit implementation, one can write their own function (using the default control unit as a nested function call as desired). The I/O unit parses input and hands it to the control unit which defines the agent behavior.

## Memory Unit

The memory unit is responsible for managing context length and is used by the control unit in conjunction with the llm to make sure context length does not exceed its limit. Programs define their memory unit similar to logic/control units and they can be enhanced in the same manner as well.

## Autonomous Agents

### **Initial Plan**

The plan will live on the agent’s description within the deployment. This is retrieved at runtime (startup or per-conversation).

### **Plan Storage**

When we want to update a plan (dreaming, agent self-modification, manually, etc), we modify the deployment description. Then the system eventually picks it up for new conversations/runtimes. This prevents us from having two sources of truth to manage. This also means plan modification will follow our (still undefined) versioning rules naturally.

To prevent adverse effects of a plan mutating mid conversation, we will save the plan at the beginning of a conversation and use this throughout the conversation.

### **Multi-turn agents**

## Autonomous Agent Types

### **Single Task Agents**

### **Cooperative Agents**

1. Manager / Worker Model
2. Planner / Worker Model

## Agent Runtime Environment

The runtime environment will look different depending on the deployment architecture. The environment needs to contain our framework code, custom extensions, and the definition of the machine (configuration, secrets, ect).

Below is an example of an image we can use when deploying in a serverless environment via aws lambda functions.

- AWS Lambda Python
  - Different runtimes will have different base images. Project code will need to describe how to build images for different deployment types. AWS Lambda Python is a fine starting place (for local dev as well)
- Framework / Builtin Control Unit(s) / Builtin Tools (August Image)
  - Although the framework will have a common interface, its implementation may vary by deployment type.
- Custom Control Units / Custom Tools
  - If Users define their own tools or want to include others, they can build an image where it is installed. We do not care how this happens (pip install wheel, etc)

Program definition, configuration, secrets, etc do not live on the image and will be read at runtime. This means we do not need a new image for each program / machine. Similarly, machines can mount a directory which will allow basic program code customization without image management.

## Configuration

In a deployment, customers will need to be able to specify configurations and credentials available at runtime to tools.

## Agent Repository Structure

The agent framework will include customizable implementations of control_units and tools, so users will be able to describe many machines purely in terms of yaml definition.

Many will need to customize capabilities, and can extend the runtime to define their own control units and logic units. If these units are simple and do not require additional dependencies, we can include them in a directory which will be available to the runtime. One can create a custom image for the runtime to handle more complex customization.

company_machine/├── machine/│  ├── machine.yaml│  ├── programs/│  │  ├── manager.yaml│  │  ├── qa.yaml│  │  ├── worker.yaml│  ├── mounted_directory/│  │  ├── qa_control_unit.py├── runtime/│  ├── Makefile│  ├── Dockerfile│  ├── poetry.toml│  ├── src/│  │  ├── control_units/│  │  │  ├── __init__.py│  │  │  ├── worker_control_unit.py│  │  ├── logic_units/│  │  │  ├── __init__.py│  │  │  ├── logic.py│  └── tests/│    ├── test_control_units.py│    ├── test_logic_units.py 

## Security

Agent logic units will need access to credentials and other secrets. We need to provide access to this information via our interface. AWS lambda functions use vault for secret storage, so our AWS implementation will use this under the covers..

LLM responses may be erratic and cannot be trusted. Prompt injection attacks mean that llm responses are generally untrustworthy. Even without prompt injection, agents can still mis-use functions. Programs need to be minimally scoped and agent design must assume nefarious usage. Secrets cannot be accessible to the llm. For example, if a program wants to execute code from the agent, it should use a separate environment to execute the code to prevent secrets from leaking. Memory write/delete should be limited to the scope of the conversation. Modification via dreaming needs to undergo QA and be easily reversible.

We draw our security boundary at the machine level. This means a malicious program has access to all the resources of anything on its machine. Permissions and secrets need to be treated appropriately. To silo programs or groups of programs, create two separate machines to run them. Since the communication interface is identical between machines and programs, this should be a change in architecture more than a logical change. Similarly, memory between machines is not shared.

Since some agents will be system aware, deployments will need to enforcing crud permissions [similar to kubernetes](https://kubernetes.io/docs/reference/access-authn-authz/authorization/). This will likely be deployment specific and may be beyond the scope of the open source framework.

The agent framework will provide programs with pluggable memory. This provides agents with another avenue of communication/collaboration, but also needs to be siloed if desired.

## Agent Versioning

Program and machine specifications will have a version which conforms to traditional semantic versioning. Users will be responsible for maintaining this in their own CI systems. This should rev on version changes (new runtime image, different configuration, etc). Interestingly, as agents learn in deployed systems (ie, memories or insights), they may eventually change sufficiently to warrant a new version of the agent or something similar.

For example, a tool which derives insights from a conversation to use for future conversations will likely not need to manage versioning, but it needs to live alongside capabilities to view, or remove these insights. A dreaming tool or agent will need to provide hooks to integrate with CI to modify the agent spec and version.

### **Restore Backup**

Agent restoration consists of more than just the agent code/configuration at a particular time. It also may include experiences up to a given point and time. In addition to being able to revert the spec and redeploy an agent (easily managed by version control), behavior altering tools need hooks to rollback state to a given point in time. The framework will provide hooks for this, but the onus becomes on the tool developer to implement these features. The framework can provide functionality to make this easier (such as automatically storing versions in memory records).

## Agent Evaluation

### **A/B Testing**

### **Promotion**

## Inter-agent Communication (Contract between agent container and deployment env)

## Deployment Environment

### **Agent Management**

### **Monitoring**

### **Logging**
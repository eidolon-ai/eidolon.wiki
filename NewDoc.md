# Introduction

The eidolon framework represents a sophisticated architecture for designing and operating agent-based systems. It is purpose-built to support the agile development of software agents—modular components designed to perform specific tasks autonomously
within a distributed computing environment. At its core, the eidolon system facilitates an extensive range of functionalities, enabling developers to construct, customize, and scale agent operations effectively.

This document provides a detailed description of the eidolon architecture, focusing on the core elements that constitute an agent-based infrastructure. Central to this is the **AgentMachine**, a runtime environment that executes **AgentPrograms**.
Each of these programs is driven by an **AgentCPU**.

# 2. Fundamentals of Agent Architecture

Understanding the eidolon framework requires familiarity with the foundational elements of agent architecture. This section explores the key concepts, structures, and modularity mechanisms that underpin the framework, providing an architectural
blueprint for building software agents.

## 2.1 AgentMachine

The **AgentMachine** serves as the operational environment where **AgentPrograms** are executed. It also defines the **AgentMemory** which serves as the underlying persistent storage accessible to anything running on the machine (agents, cpu, etc). It provides the necessary infrastructure such as process management, memory allocation, and input/output handling required for agents to perform their
tasks. In essence, the AgentMachine is akin to an operating system specifically tailored for agents, allowing them to run in isolation or collaboratively within a distributed network.

## 2.2 AgentPrograms

At the core of the AgentMachine's task execution lies the **AgentProgram**, which encompasses two essential components:

- **The Runtime Code**: The executable part of the agent that contains the logic and behaviors necessary for performing the agent's functions.
- **The Specification**: A structured definition that outlines the agent's capacities, communication schemata, and interaction protocols. It acts as a blueprint, providing the necessary information to the AgentMachine for effective execution and
collaboration with other agents.

## 2.3 AgentCPU

The **AgentCPU** is the organizational nucleus of an individual AgentProgram, analogous to the central processing unit in traditional computing architecture. It coordinates all internal processing units, enabling the seamless flow of data and
instructions within the agent. The AgentCPU is composed of several key units:

- **I/O Unit**: It interfaces with the external environment, allowing the agent to send and receive messages. The I/O Unit is responsible for encoding and decoding data, ensuring that the agent can communicate with other systems and agents
effectively.
- **LogicUnits**: These units consist of function calls or tools that provide the computational logic for executing tasks. They form the operational layer that processes inputs and generates appropriate outputs based on the agent's programming.
- **MemoryUnit**: This unit encompasses the mechanisms for storing and retrieving information critical to the agent's state and operation. It enables the agent to maintain continuity and context over its lifecycle.
- **LLMUnit**: Dedicated to facilitating interactions with large language models, the LLMUnit streamlines the communication between the agent and complex language processing services, transforming standardized requests into actionable responses.

The architecture's modularity allows developers to customize each unit, creating tailored solutions for specific tasks or operational requirements.

## 2.4 Modular Design and Pluggability

One of the eidolon framework's central tenets is its modular design and the pluggability of its components. Developers can easily swap out or upgrade individual units within the AgentCPU, such as replacing a basic MemoryUnit with one that has more
sophisticated retrieval algorithms or integrating a new LogicUnit specialized for particular calculations or data processing tasks.

This modularity facilitates extensibility, allowing the agent architecture to scale and adapt as the complexity of tasks and the overall system requirements evolve. It also promotes reusability, where standardized units can be shared across multiple
AgentPrograms, enhancing development efficiency and system coherence.

## 2.5 Communication and Interoperability

Agents within the eidolon framework are designed to work both independently and as part of larger, collective operations. To support this, the architecture emphasizes communication and interoperability. Agents are equipped with the capability to
exchange data and messages in a standardized format, delineated by their specifications, making it possible for them to cooperate on complex tasks or distribute workloads.

As part of this communication strategy, the AgentMachine manages the necessary networking and messaging protocols, ensuring that agents can discover each other and coordinate their actions reliably within the network.

# 3. Components of the AgentCPU

Within the architectural construct of the AgentProgram, the Agent Central Processing Unit (AgentCPU) serves as the pivotal component orchestrating the various processing units that collectively perform the agent's functions. Reminiscent of the
central processing unit in a classical computer, the AgentCPU not only coordinates the execution of tasks but also ensures harmonious communication and synchronization among the disparate yet interdependent units. It is this central entity that
establishes a coherent execution order and manages the intricate workflow within the AgentProgram, maintaining a seamless operational cadence.

The AgentCPU's coordination responsibilities encompass a broad range of activities—orchestrating the data flow between units, enforcing operational dependencies, and aligning execution sequences to optimize performance and responsiveness. By
mediating interactions, the AgentCPU supports a distributed processing paradigm where each unit contributes its specialized capabilities towards achieving the agent's overarching operational goals. Whether it is managing the initiation of boot-up
sequences or scheduling requests to handle real-time inputs, the AgentCPU's smart scheduling capabilities are essential in managing concurrent processes and maintaining the state consistency required for the AgentProgram to operate effectively. The
intelligent design of the AgentCPU also allows it to scale and adapt its coordination strategies dynamically, based on the current context and the complexity of operations across the processing landscape.

The AgentCPU embodies the ethos of the AgentProgram's design—modular, flexible, and adaptable—scaling up or down its coordinated efforts in accordance with the computational demands and complexity of the tasks at hand. Its architectonic role in
facilitating scalable, efficient operations while ensuring continuity and consistency across processes is a testament to its foundational significance within the eidolon framework. Each processing unit, whether dealing with logic, memory,
input/output, or language model interactions, relies on the AgentCPU to unify their functions into a singular, cohesive workflow that drives the agent's performance within its operational domain.

## CPU and Processing Units Coordination

The AgentCPU's primary function is to manage and coordinate the various Processing Units within an AgentProgram. This involves initiating process sequences, handling inter-process communication, and maintaining the synchronization of operations. As
the central controller, the AgentCPU ensures that each Processing Unit receives the right data at the right time and that the output from one unit is correctly passed on to the next unit in the processing chain.

### Task Scheduling and Resource Management

The AgentCPU uses a task scheduling system to allocate processing time and prioritize tasks across the different Processing Units. The scheduling system is designed to optimize throughput and ensure that real-time processes are handled with minimal
latency. The AgentCPU continuously monitors resource utilization within each unit, dynamically adjusting allocations to meet changing processing demands.

### Data Dependency and Flow Control

The AgentCPU manages data dependency between Processing Units by implementing a flow control mechanism that ensures the correct sequence of operations. This involves tracking the state of each unit and managing the passage of control signals and
data, which prevents bottlenecks and ensures smooth execution of tasks across the units.

### Concurrent Process Handling

In dealing with concurrent processes, the AgentCPU must prevent race conditions and manage shared resources effectively. By employing lock and synchronization mechanisms, it ensures that concurrent access to shared resources does not result in
conflicts or inconsistent states. The AgentCPU's design allows it to handle multiple threads of execution, enabling the AgentProgram to perform parallel processing and improve overall efficiency.

### Service Availability and Fault Tolerance

The AgentCPU is built to maintain high availability and robust fault tolerance. It adopts strategies to detect and recover from process failures, implementing retries and fallback methods to maintain service continuity. By managing exceptions and
errors at the process level, the AgentCPU ensures that individual failures do not escalate into system-wide issues.

In summary, the AgentCPU acts as the orchestrator for the multitude of specialized Processing Units within an AgentProgram. Its design and functionality are focused on efficiency, reliability, and the ability to adapt to various computational loads,
making it a quintessential element of the agent's architecture.

## I/O Unit

The I/O Unit within the AgentCPU framework serves as the primary interface for the ingress and egress of data, transforming and conveying information between the agent and its external environment. Tasked with interpreting incoming and outgoing
data, the I/O Unit's operations are built into methods such as `process_request`, which marshals incoming prompts into LLM messages. The accuracy and integrity of the data conversion processes performed by the I/O Unit are critical, as they enable
the agent to understand user requests and system prompts, and then respond appropriately.

The I/O Unit is designed to handle different types of messages. Utilizing classes such as `UserTextCPUMessage`, `SystemCPUMessage`, and `ImageCPUMessage`, the unit can manage textual interactions from users and system-triggered messages, as well as
handle multimedia content represented through image URLs, using a base IO interface. A unique UUID is generated for each image, which is then stored and managed by the File Memory within AgentOS, epitomizing the flexibility and power of the I/O unit
to deal with multiple data formats.

Additionally, the I/O Unit incorporates boot prompt flags within CPU messages to differentiate initialization commands from standard operational prompts, which is essential for the proper bootstrapping of the agent's environment. This distinction
plays a key role during the AgentProgram startup sequence, ensuring all necessary preparatory instructions are processed before regular operations commence.

Moreover, the `process_response` method is poised to handle the agent's output, formatting the response in a way that can be interpreted by the external systems or users interfacing with the agent. This feature of the I/O Unit accentuates its role
in ensuring the bi-directional flow of information is kept consistent and in adherence to established communication schemas.

In essence, the I/O Unit is engineered to ensure that all communication transiting through the AgentProgram, be it user inputs, system commands, or agent-generated responses, is accurately rendered for the intended recipient, whether human or
machine. This unit embodies the communicative link, intricately binding the agent to its operational context and the broader digital ecosystem in which it operates.

## MemoryUnit

The `MemoryUnit` in the Eidolon SDK serves as an abstract base class that specifies the interface for memory storage operations within the AgentCPU framework. The primary responsibility of the MemoryUnit is to manage the recording and retrieval of
messages exchanged during agent interactions.

The `eidos/cpu/memory_unit.py` source code provides a blueprint for the essential functions a MemoryUnit implementation must provide:

- **storeMessages(CallContext, List[LLMMessage])**: This method is used to store a list of messages associated with a particular call context. It's an asynchronous method that gets passed the call context, which uniquely identifies an interaction
sequence, along with the messages that need to be stored for that context.

- **storeBootMessages(CallContext, List[LLMMessage])**: This method is similar to `storeMessages` but is designated for storing messages that are part of the initial interaction sequence with the agent, commonly referred to as the "boot messages".
This can include initial instructions or settings relevant to the start of a session.

- **storeAndFetch(CallContext, List[LLMMessage])**: Beyond just storing messages, this method also returns the full conversation history for the given call context. This is useful for providing a complete picture of an ongoing conversation
immediately after new messages have been recorded.

To facilitate these functions, the MemoryUnit also requires concrete implementations of the following abstract methods:

- **writeBootMessages(CallContext, List[LLMMessage])**: An implementor of a MemoryUnit is expected to define how boot messages are stored persistently.

- **writeMessages(CallContext, List[LLMMessage])**: This method should define the strategy for storing standard messages during regular operations.

- **getConversationHistory(CallContext)**: This asynchronous method is called to retrieve the conversation history corresponding to a particular call context, providing a log of all interactions which have occurred within that session.

It is important for implementations to handle these operations efficiently to ensure they do not become bottlenecks in the performance of the agent system. Furthermore, specific implementation details such as data format standardization, error
handling, and data integrity checks are expected to be defined in the concrete classes that extend this base `MemoryUnit`. The functions define the contract that all specialized memory units must adhere to, ensuring modularity and a standardized
approach to memory handling within the AgentCPU architecture.

## LogicUnits

Within the Eidolon SDK, LogicUnits are responsible for encapsulating logic that can be executed by an agent. These are important for structuring the decision-making processes and computational logic that agents use to interact with their
environment, users, or other systems.

LogicUnits use the `llm_function` decorator to expose methods as executable actions that can be invoked by the agent's language model. Each method decorated with `@llm_function` represents a self-contained unit of logic or computation. Below are the
essential characteristics and functions of a LogicUnit within the Eidolon SDK:

### Characteristics of LogicUnits
- **Modularity:** LogicUnits define specific functionalities that are abstracted away from the rest of the system, promoting encapsulation and reuse.
- **Asynchronicity:** Methods in LogicUnits are asynchronous, which allows them to work seamlessly with other parts of the asynchronous Eidolon platform.
- **Decorators:** The `llm_function` decorator is used to signify which methods are accessible by the agent's language learning model (LLM) as callable actions.

### Functions of LogicUnits
- **Exposed Methods using llm_function:** Methods are exposed using `@llm_function` to indicate they should be callable by the agent’s LLM. These methods perform distinct actions, such as mathematical operations—addition, subtraction,
multiplication, division—or search operations within a codebase.
- **Return Types:** These methods return various types, ranging from simple data types like floats to complex structures which may include search results, package listings, or source code content.
- **Documentation Strings:** Each method contains a documentation string (docstring) that describes its functionality, parameters, and return types. This aids in understanding the purpose and usage of the method within the SDK.

### Implementing a LogicUnit
The implementation details often involve:
1. Subclassing from `LogicUnit`.
2. Defining methods with computational logic inside the subclass. Each method should be designed to perform a standalone task.
3. Annotating these methods with `@llm_function` to enable them to be discovered and used by the agent's language model.
4. Writing docstrings for each method to explain its functionality and usage, ensuring clarity and maintainability.

In practice, a LogicUnit might define methods that can perform basic math operations or execute a code search within a directory of files. When invoked, the methods will perform their logic and return a result that the agent can use to proceed with
its interactions. Documentation for each method is crucial to maintain a clear understanding of the responsibilities and capabilities of the LogicUnit.

To summarize, LogicUnits form a fundamental component of the Eidolon SDK, providing clearly defined, modular units of logic that can be incorporated into an agent’s processes. This organized structure of logic encapsulation is key to building
versatile and intelligent agents by permitting task-specific computational procedures to be defined and executed within the agent framework.

## LLMUnit

The `LLMUnit` is a critical conceptual component of the Eidolon SDK, tasked with the management and interaction with Language Learning Models (LLMs) like OpenAI's GPT models. Here, "LLM" refers to any complex model capable of understanding and
generating human-like text. The LLMUnit is designed to be an intermediary between these sophisticated AI models, the software agent, and the tasks it needs to perform.

The LLMUnit class is an abstract base class, which means it provides a template for creating concrete subclasses that implement specific behavior. In the Eidolon SDK, the LLMUnit extends the `ProcessingUnit` class, making it part of the broader
processing framework within the agent system.

The core functionality of an LLMUnit involves its ability to execute requests using an LLM and parsing the responses from the LLM to be usable within the agent system. This involves exchanging messages in a way that an LLM can work with, dealing
with intricacies such as token limitations and formats.

Here is a deeper dive into the key abstract method within `eidos/cpu/llm_unit.py`:

- **execute_llm(CallContext, List[LLMMessage], List[LLMCallFunction], Union[Literal["str"], Dict])**: This method signature reflects its core purpose. It takes a `CallContext` which provides the context for the request, such as the current state of
a conversation. It takes a list of `LLMMessage` objects, which represents the collected input for the LLM, and a list of `LLMCallFunction` objects which describe tools that may influence how the LLM processes the messages. The output format is
specified, which determines how the response from the LLM should be structured, whether as a string or a more structured dict response. The return type is an `AssistantMessage`, which encapsulates the response from the LLM for use by the agent
system.

The LLMUnit is also associated with `LLM_MAX_TOKENS`, a dictionary that maps model names to the maximum number of tokens they support—this informs how the unit will manage token budgets when generating responses from the LLM.

The subclasses of LLMUnit must implement the `execute_llm` method to be functional. This method is critical to the agent’s ability to perform complex language tasks, as it calls to the actual LLM with prepared input and processes the results into a
form that the agent can use to continue its operations.

### Key Points
- The unit handles communication between the agent and external LLMs, managing the complexities of issuing requests and interpreting responses.
- It must respect token limitations, which vary by the model used.
- As an abstract class, LLMUnit requires concrete implementations to define the specifics of communication with a given LLM.

To leverage an LLMUnit within an agent, integration with an actual LLM provider like OpenAI—through API calls or other interfaces—is necessary. Practical implementations would handle task-specific interactions, such as issuing prompts to generate
text, answering questions, or any natural language generation task aligned with the agent's functions.

In summary, the LLMUnit is a vital abstraction that enables the Eidolon SDK’s agents to tap into the capabilities of modern LLMs, thus opening pathways to rich interactive experiences and intelligent automated processes. The design of LLMUnit as a
ProcessingUnit subclass ensures that it seamlessly fits into the larger operational framework of the AgentCPU, contributing to the system's overall strength in language-based tasks.

## Additional CPU Components

Within the Eidolon SDK, the `eidos/cpu` package includes a variety of additional CPU components vital to the operation of advanced software agent systems. These components fulfill specific roles within the agent architecture, enhancing the
flexibility of agent capabilities.

##### OpenAIAssistantsCPU
The `OpenAIAssistantsCPU` is a specialized component designed to interact directly with OpenAI's suite of models. It contains functionalities like processing files for use, creating assistants based on the GPT model specified, and handling the
bootstrapping of messages.

This unit is notable for its comprehensive handling of an agent's interaction with OpenAI services, including creating and maintaining conversations, processing uploads (like images), and orchestrating the execution of tools through the assistant.
It's designed to manage not only the generation of responses based on inputs but also to operate secondary logic when the LLM requires further actions—essentially acting as a bridge between the general-purpose agent CPU and the specific requirements
of OpenAI's APIs【3†source】.

These additional CPU components underscore the SDK's commitment to offering a robust and extendable framework for agent development. Each component—be it conversational logic, summarization, or integration with third-party services like
OpenAI—serves to enhance the agent's operation, making it more adaptable, intelligent, and responsive to the demands of complex interactive tasks. The separation of these concerns into dedicated units also aligns with the SDK's modular design
philosophy, allowing developers to plug in the needed functionalities while maintaining a clean and maintainable codebase.

4. **Structure of an AgentProgram**
   - **Specification and Runtime Code**
     - Discuss the composition of an Agent's specification alongside its executable runtime.
   - **Uniform Schema Approach**
     - Emphasize the significance of input and output schemas for interoperability.
   - **Configuration Parameters**
     - Explain the role of diverse configuration parameters in defining an agent's capabilities and identity.
   - **Lifecycle of an AgentProgram**
     - Describe the transient nature and execution lifecycle of an AgentProgram, with a focus on state management implications.
   - **Introduction to "Tree of Thoughts" (ToT)**
     - Integrate details from `eidos/agent/tot_agent` regarding the Tree of Thoughts model for complex agent decision-making.

5. **Memory Management**
   - **AgentMemory Interfaces**
     - Delve into the different storage interfaces provided by AgentMemory.
   - **Implementations for Memory Types**
     - Discuss the diverse implementations of memory types, including database and in-memory solutions.
   - **Handling Files and Multi-Modal Data**
     - Shed light on multi-modal input management within memory interfaces.
   - **Memory Parsers and Transformers**
     - Introduce available parsers for various formats and document transformation tools featured in `eidos/memory/parsers` and `eidos/memory/transformer`.

6. **Agent Operating System (AgentOS)**
   - **Systems-Level Agent Management**
     - Describe the environment created by AgentOS for the execution and administration of AgentPrograms seen in `eidos`.
   - **Resource Registry and its Role**
     - Explain the resource registry concept, its similarities to Kubernetes resource models, and its significance within the `eidos/system`.
   - **I/O and Agent Communication**
     - Discuss the methods available for agent communication, enabled by I/O subsystems and the implementation of REST endpoints.

7. **Lifecycle of Conversations**
   - **State Management in Agent Dialogues**
     - Outline the state machine methodology applied to the lifecycle of conversations between agents.
   - **Handling Complex State Transitions**
     - Use practical examples to illustrate the complexities involved in agent state transitions using scenarios like a worker/manager relationship.

8. **Utility and Support Services**
   - **Shared Utilities**
     - Detail common utilities like logging and schema-to-model converters offered by `eidos/util`.
   - **Maintaining System Robustness**
     - Discuss best practices for a robust and scalable agent network, underscored by supportive services.

9. **Extended Examples and Use Cases**
   - **Simplified Agent Use Cases**
     - Present a basic chatbot agent use case that demonstrates simple conversation handling.
   - **Complex Worker/Manager Interaction Patterns**
     - Offer an in-depth look at a complex agent interaction pattern to showcase the system's dynamic interaction capabilities.

10. **Conclusion**
    - Summarize the document, reaffirming the importance of the concepts detailed.
    - Encourage application of the documented knowledge for customization or development of new agents within the eidolon framework.
    - Point to additional resources and further reading within the eidolon system for deeper investigation.


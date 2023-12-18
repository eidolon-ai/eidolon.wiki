
# Getting Started Guide

This guide will help you set up a basic project using Eidos SDK.

## Step 1: Install Eidos SDK

First, you need to install the Eidos SDK. Open your terminal and run the following command:

```bash
pip install eidos-sdk
```

## Step 2: Define your Machine
todo, we should have a named default here which just works. Perhaps as an argument when starting the server.

Next we will create a **Machine** resource. This describes what forms of memory the system will use.

```bash
mkdir hello_world
vim hello_world/machine.yaml
```

```yaml
apiVersion: eidolon/v1
kind: Machine
spec:
  file_memory:
    implementation: "eidos_sdk.memory.local_file_memory.LocalFileMemory"
    spec:
      root_dir: "/tmp/hello_world"
  symbolic_memory:
    implementation: "eidos_sdk.memory.local_symbolic_memory.LocalSymbolicMemory"
  similarity_memory:
    spec:
      vector_store:
        implementation: "eidos_sdk.memory.noop_memory.NoopVectorStore"
```

## Step 2: Create an Agent

Now it is time to create your first **Agent**. Create a directory and add a yaml file to describe the resource.

```bash
vim hello_world/hello_world_agent.yaml
```

```yaml
apiVersion: eidolon/v1
kind: GenericAgent

metadata:
  name: hello_world

spec:
  description: "This is an example of a generic agent which greets people by name."
  system_prompt: "You are a friendly greeter who greets people by name."
  user_prompt: "Hi, my name is {{name}}"
  input_schema:
    name:
      type: string
      description: The caller's name
```

## Step 4: Run Eidos Server

Finally, run your machine using eidos-server.

```bash
eidos-server hello_world
```

And that's it! You have successfully set up a basic project using the Eidos SDK.

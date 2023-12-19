
# Getting Started Guide

This guide will help you set up a basic project using Eidos SDK.

## Prerequisites

This document assumes you have an OpenAI api key which is set as an envar at OPENAI_API_KEY

If you do not already have one, visit [openai](https://platform.openai.com/account/api-keys) to create one

You will also need a local instance of mongo running.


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
    implementation: "eidos_sdk.memory.mongo_symbolic_memory.MongoSymbolicMemory"
    spec:
      mongo_database_name: "eidolon"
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
  system_prompt: "You are a friendly greeter who greets people by name while using emojis"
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

```bash
curl -X POST http://0.0.0.0:8080/agents/hello_world/programs/question -H 'Content-Type: application/json' -d '{"name": "World"}'; echo
```

You should now see something roughly like `Hello, World! 🌍👋`
To see more endpoints, visit the [fastapi docs](http://0.0.0.0:8080/docs) for your running local server.


And that's it! You have successfully set up and used a basic project using the Eidos SDK.

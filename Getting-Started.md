
# Getting Started Guide

This guide will help you set up a basic project using Eidos SDK.

## Prerequisites

* [Python 3.11](https://formulae.brew.sh/formula/python@3.11)
* OpenAI api key: You should have an [OpenAI api key](https://platform.openai.com/account/api-keys) which is set as an envar at OPENAI_API_KEY.


## Step 1: Install Eidos SDK

First, you need to install the Eidos SDK. Open your terminal and run the following command:

```bash
pip install eidos-sdk
```

## Step 2: Create an Agent

Now it is time to create your first **AgentProgram**. Create a directory and add a yaml file to describe your resource.

```bash
mkdir hello_world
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

## Step 3: Run Eidos Server

Finally, run your machine using eidos-server.

```bash
eidos-server -m local_dev hello_world
```

> **_NOTE:_** The `-m local_dev` option specifies using the `local_dev` builtin Machine resource. This machine uses in-memory symbolic memory rather than mongo, so state will disappear between server restarts.

## Step 4: Try it out!

Head over to the [swagger ui](http://0.0.0.0:8080/docs) to "Try it out" or curl from your terminal window.

```bash
curl -X POST http://0.0.0.0:8080/agents/hello_world/programs/question -H 'Content-Type: application/json' -d '{"name": "World"}'; echo
```

You should now see something roughly like `Hello, World! 🌍👋`
To see more endpoints, visit the [fastapi docs](http://0.0.0.0:8080/docs) for your running local server.


And that's it! You have successfully set up and used a basic project using the Eidos SDK.

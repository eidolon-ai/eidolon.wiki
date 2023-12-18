
# Getting Started Guide

This guide will help you set up a basic project using Eidos SDK.

## Step 1: Install Eidos SDK

First, you need to install the Eidos SDK. Open your terminal and run the following command:

```bash
pip install eidos-sdk
```

## Step 2: Create an Agent

Now it is time to create your first agent. Create a directory and add a yaml file to describe the resource.

```bash
mkdir hello_world
touch hello_world/hello_agent.yaml
```

```yaml
apiVersion: eidolon/v1
kind: GenericAgent

metadata:
  name: ExampleGeneric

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

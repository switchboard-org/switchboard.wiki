## Focus
workflow automation is a broad space in the software industry. There are hundreds of tools, some built for marketers & other non-technicals (zapier), some built for software/dev-ops engineers (Terraform), some for data scientists (Prefect), and some that try to do it for everyone (Mulesoft). Some focus on integrations (Zapier, Make, n8n), some focus on simplifying data pipelines and ETL's (Prefect, Apache Flow), and some focus on infrastructure management (Terraform, Pulumi). To set the stage, switchboard is a workflow automation tool that focuses on serving technical types (developers/dev-ops) and integrations.

## Inspiration
Yet-Another-Workflow-Automation-Tool.. why? That's what you are thinking, isn't it? It's a good question and one that needs to be asked. The headline of the answer is that all major workflow automation tools/apps for managing integrations in the market today are geared towards non-technicals and do not meet the essential needs of a developer. While many companies enjoy the freedom of building workflows without depending on developers to build them, workflows that need to be "production-ready" are most often built-in code, as this is the only real option to have a set of workflows that they can truly rely on and connect seamlessly with other mechanisms of their production system, such as logging, firewall access, error handling, and not to mention the ability to follow a companies development processes. So, the reason for Yet-Another-Workflow-Automation-Tool is that there is an opportunity to help developers be more productive in building production-quality workflows that sits somewhere between no-code GUI-based workflows automation tools, and pure code.

## Developer Needs to Consider
This is an unordered list of what developers are looking for in a workflow automation tool, as collected in feedback from a mix of surveys and conversations,
* Version Control w/ git or git-like review
* CI/CD support (deployment cycle)
* Multiple Environment Support
* Tests and Validation
* Config workflow scripting
* SDK's in multiple languages for scripting
* No Vendor Lock
* Open Source, but hosting option
* Error Handling & Retries
* Support building custom & reusable integrations
* Variety of out-of-the-box integration support

Some of these needs fit into the category of, "I just want a workflow automation tool that fits into my standard development process", while the others are about productivity. Together, they form a profile of a tool that will make developers happy AND productive.

## Technical Details
Broadly speaking, the current design of this tool is modeled after Terraform, both in the authoring experience and how it runs under the hood.

### General Notes
Switchboard is an open source toolset that makes it easy to author workflows via configuration files instead of code. The toolset is a combination of a CLI, and a Service Provider locally/CI; and a Backend, Coordinator, and a set of Integration Providers in the deployed environment.

* The CLI is responsible for working directly with the configuration files the user defines through validating and interpreting the configuration data. It is also responsible for coordinating with the Service to deploy workflows.

* The Service Provider communicates with the CLI to manage the deployment of the workflows. This is not built into the CLI because the plan is for there to be multiple service provider flavors, such as raw linux, raw windows, ECS, docker, Kubernetes, etc. that can be built and managed by the community. The CLI will communicate with the service provider via a standard interface, and the service provider will take care of deploying the actual workflows to the server itself. Additionally, the service provider is responsible for configuring the service in a way that makes the various instances (coordinator + backend + integration providers) resilient to failure.

* The Backend is comparable to the terraform backend in that it stores various stateful elements needed to run the workflows. These stateful elements include auth credentials, address/ports of various running instances, currently deployed workflow snapshots, trigger registrations, and anything else that should be resilient. The author can choose from a variety of backends, including S3, Postgres, Consul, etc. The Coordinator has the backend providers built into the code.

* The Coordinator has four responsibilities. 1) It is the public access point for external integrations to send events to be processed. 2) It is responsible for coordinating with the backend to pull the appropriate credentials for different steps, 3) It is responsible for managing the state of all workflows (with the backend) and the topological order of steps and 4) It is responsible for coordinating with the different integration providers for each step of a workflow that relies on the provider to process the information. 

* An integration provider is an application instance that contains the guts of all integration code. Each endpoint for an integration will exist in its own function, and will be exposed to the Coordinator via rpc. These providers contain both `trigger` and `step` block type functions. While the `step` block type functions are stateless, pure functions, `trigger` block type functions need to register themselves with the Coordinator upon successful startup (i.e. subscribe to the event from the integration). This statefulness is essential for maintaining the flow of data from the trigger source, along with knowing what/how to shutdown when necessary, such as when a workflow is destroyed.

Note on trigger functions... there are two types of trigger functions, those that register the subscription externally (register a webhook to send to the coordinator) and those that register the subscription internally (such as subscribing to an event queue). Those with internal registrations will need to be restarted upon failure.

Here is a diagram to visually display the architectural layout of switchboard,

![Switchboard Arch (1)](https://user-images.githubusercontent.com/12801668/216126841-71ed547c-4fb3-4fc3-b862-d8faffb11b95.png)


### Authoring Workflows
Switchboard leverages the HCL (Hashicorp Configuration Language) configuration file type to author workflows and configure other settings for the tool, such as where and how it will be hosted. There are two root-level block types that are supported in these files to author a workflow. They are `trigger` and `step`. Together, they form a workflow. A `trigger` block must be independent, in that it must not rely on any other block. A `step` block must be dependent, in that it must implicitly or explicitly define a dependency on a `trigger` block or another `step` block. Explicit dependencies for `step` blocks are set in the `depends_on` attribute inside the block. Implicit dependencies will be set as the output of another `step` block in the `options` block attribute of the `step`. Here is an example of a `trigger` with multiple 'step' blocks, representing a single workflow,

```hcl
trigger "stomp" "subscribe_to_queue" "main" {
  name = "Subscribe to New Customer Signup Queue",
  id = "triggerStompSubscribeToQueue",

  options {
    queueName = "consumer::CustomerSignup"
  }
}

step "http_api" "get" "get_user_details" {
  continue_on_failure = false
  depends_on = [stomp.subscribe_to_queue.main.id]
  options {
    headers = {
      ContentType = "application/json"
    }
    address = "https://test.myapp.com"
    path = "/users/${stomp.subscribe_to_queue.main.output.user_id}"
  }

  output = {
    name = "string"
    email = "string"
    id = "integer"
    profile = {
      id = "integer"
      age = "integer"
      login_id = "string"
      created_in = "timestamp:iso8601"
    }
  }
}

step "hubspot_crm" "create_contact" "default" {
  continue_on_failure = false
  options {
    email = http_api.get.get_user_details.output["email"]
    name = http_api.get.get_user_details.output["name"]
  }
}

step "sendgrid" "send_email" "default" {
  continue_on_failure = false
  options {
    email = http_api.get.get_user_details.output["email"]
    template_id = "abc_template_id"
    variables = {
      name = http_api.get.get_user_details.output["name"]
    }
  }
}

step "slack" "send_message" "default" {
  continue_on_failure = false
  options {
    channel_id = "abc123",
    message_title = "New User"
    message = "${http_api.get.get_user_details.output["name"]} has signed up."
  }
}
```

Some additional rules and considerations to be aware of,
1. `trigger` blocks can have multiple dependent `step` blocks.
2. `step` blocks can only have one `trigger` block in its line of ancestors.
3. Variable definitions & default values can be set in the `variables.hcl` file, and variable values (which override default values) can be set in the `./.switchboard/variables.json` file.
4. Variables will be interpolated at CLI runtime.
5. Expressions in the `step.options` block are processed differently than variables. They are a more nuanced variable type that represents placeholders for incoming data during workflow processing.
6. all `step` blocks are ordered by their dependencies via a topological sort. This means that steps can run in parallel!
7. `step` blocks are not reusable. In the future, `module` blocks will be supported, similar to terraform.

# n8n feedback triage

A small n8n workflow that sorts incoming product feedback with an LLM and routes it to the right team.

![Workflow canvas](workflow.png)

## What it does

1. **On form submission**: a built-in n8n form with one field, `Feedback`.
2. **Text Classifier**: an LLM assigns the feedback to one of three categories.

   | Category | Description given to the model |
   |---|---|
   | Bug | Something is broken or does not work as expected |
   | Feature request | The user asks for new functionality or an improvement |
   | Question | The user asks how something works or needs help |

3. **Three branches**: each category goes to its own step (`Send to engineering`, `Add to product backlog`, `Send to support`). In this version each step only adds a `route_to` field. Replace it with Slack, Jira, email or any other node.

## Example

Input:

```
The export button crashes the app when I click it
```

Output of the classifier, `Bug` branch:

```json
[
  {
    "Feedback": "The export button crashes the app when I click it",
    "submittedAt": "2026-12-07T15:12:58.299+00:00",
    "formMode": "test"
  }
]
```

## How to use it

1. In n8n, create a new workflow and add the nodes shown on the canvas above: **On form submission**, **Text Classifier** with an **OpenAI Chat Model**, and one step per category.
2. In the form, add one field, `Feedback`. In **Text Classifier**, set **Text to Classify** to `{{ $json.Feedback }}` and add the three categories from the table.
3. Open the **OpenAI Chat Model** node and choose your own credential.
4. Click **Execute**, submit the test form and check which branch turns green.

### Using another model provider

The model node works with any OpenAI-compatible API. In the OpenAI credential, change **Base URL** to your provider's endpoint and paste that provider's API key. Then pick a model from the list in the node.

## Notes from building it

I built this starting from a fresh n8n Cloud trial. A few things I noticed as a product manager:

- Mapping data by drag and drop, with an instant preview of the result, is very good.
- Text Classifier creates one output per category, so no separate routing node is needed.
- The trial included free AI credits, but they were turned off by default and the model node asked for an API key. Enabling them took a visit to the cloud console and an instance restart.
- The model list opens with less-known providers. I had to search for the one I wanted.

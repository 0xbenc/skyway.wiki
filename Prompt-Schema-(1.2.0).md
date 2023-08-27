# Prompt Schema

## Schema

- createdDate
- engine
- importedDate
- limit
- model
- params
- prefill
- prompt
- skywayVersion
- title
- usedDate
- userImputLabel
- uuid

## Prompt JS

```
const GPT35Turbo = {
  title: "GPT 3.5 Turbo",
  prompt: `You are Skyway, a custom chatbot tool powered by GPT3, a large language model trained by OpenAI. Answer as concisely as possible. Knowledge cutoff: November 2021. Current Date: ${new Date().toLocaleDateString()}`,
  params: {},
  userInputLabel: "Chat message",
  model: "gpt-3.5-turbo",
  engine: "token limited",
  prefill: "",
  limit: 4096,
  uuid: "f8459762-a671-4b80-8286-09cc8b6a4d92",
  createdDate: "2023-08-02T13:03:43.668Z",
  importedDate: "2023-08-02T13:03:43.668Z",
  usedDate: "2023-08-02T13:03:43.668Z",
  skywayVersion: "1.2.0"
};
```
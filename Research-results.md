# Return Workflow

## OpenAI SDK Agent - Impact of Context on Token Usage

I conducted an experiment using an OpenAI SDK agent. The agent's task was to answer a specific question about warranty conditions for "AuraLite" brand T-shirts: "I see you offer AuraLite brand T-shirts, what are the warranty conditions?"

The agent utilized a tool call to retrieve warranty information for all brands as a single string.

Initial Experiment: When the tool call returned only the warranty conditions for "AuraLite", the total token usage was 2,535 tokens with the gpt-4o-2024-08-06 model.

Second Experiment: I then added warranty conditions for two more brands to the tool's output and re-ran the experiment. This resulted in a total token usage of 3,917 tokens with the same model.

This demonstrates how increasing the context size (more warranty information in the tool output) directly leads to a higher token count, even when the core question remains the same and only a fraction of the provided context is relevant to the answer.
# What is it?

Today, an *agent* is seen as a **system capable of autonomously pursuing tasks, making decisions and taking actions using [[Artificial Intelligence]]**. However, this is too broad and sounds like a marketing phrase.

I prefer to think an *agent* is just an *orchestration and integration layer* on top a [[Large Language Models|LLM]]. It's basically a system which uses an [[Large Language Models|LLM]] to analyze inputs and produce outputs, but it's *"agentic”* capacity actually comes from *tool calling* and *prompting*.
For example, if you go to *ChatGPT*, you will be **interacting with an *agent* instead of the [[Large Language Models|model]] itself**. The **model itself is bare-bones** and doesn't contain chat memory, context management, tool calling, etc.

No model can search the internet by itself to answer a question it was provided. **The layer that allows it to do this, is what makes it an *agent***. The model then just analyzes whatever information it got from its *internet search tool*.
# What is it?

*SDD*, or *Spec Driven Development* is, from a [[Software Engineering]] perspective, a **new method** for designing, developing and maintaining applications with the usage of [[AI Agents]] as the **means of writing code**.

>[!info] This is just vibe coding, right?
> It might seem similar because it's still [[Large Language Models|LLMs]] writing the code for you, but the methodology to approach and empower the [[Large Language Models|LLM]] is totally different.
> 
> *Vibe coding* is a term used to refer to *slop development*, **with no real methodology**, relying purely on the *“vibe”* of the person prompting the model. Think of those front-end, *React* guys building the most random and useless apps with stupid  overly complex architecture decisions.

The primary artifact of *SDD* is the *specification*, which draws parallels to older [[Process Models|software process models]], like the [[Waterfall Model]], where **all requirements are agreed before development**, and **extensive planning and documentation phases** are run before ever writing the first line of code. Only this time it's called *specification* instead of [[Requirements|requirements]].
___
# How does it work?

*SDD* can be organized in seven phases, grouped into three broader groups
### Shape the work 
- #### Idea
	**Broad exploration** of options for tooling, architecture, development decisions which can be implemented in the application.
- #### Plan
	A **product map**. Contains the features, phases, dependencies of the application.

### Write the Spec
- #### Requirements
	The **business contract**. It's the **what and why** in business terms. Similar to what a developer would get from the user when [[Requirements|gathering requirements]]. It's the **features of the system** and **why they exist**.
- #### Design
	The **technical contract**. It's the **architecture** and **infrastructure** of the application. Every choice made for **every tooling and development decision**. It's the briefing developers make for each other.
- #### Tasks
	The **implementation plan**. Defines **how much work** and how to perform it. 

### Build and Verify
- #### Implementation
	Simply put. The **writing of the code**.
- #### Review
	Check the *implementation* against the contract made in the *spec*, with evidence of execution.

![[Spec Driven Development-1797100541188.webp]]

>[!tip] Each gate is a human approval.


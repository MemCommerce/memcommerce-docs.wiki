## High level flow overview

<img width="1126" alt="Screenshot 2025-07-02 at 19 29 21" src="https://github.com/user-attachments/assets/101f35ee-aec3-46a8-a2e2-a10c201c3a38" />

## Agent flow overview

Right now first we evaluate prompt generator agent - pass the prompt template from GitHub docs + the product details. The prompt generator agent generates new prompt, which is suitable especially for the product details. Then this new prompt is passed to product description creator agent. 

## Questions

* Is that flow enough ?
* Can we investigate and improve token usage?
* Do we need to use other models or model providers? Try at least with Google?
* Is it good idea to use LangGraph?


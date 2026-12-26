# Hi, I'm Xiaoyu Yang

I'm a developer with a background in photonics. I build web apps and AI tools in TypeScript, and design and simulate photonic chips in Python.

### What I do

- **Web apps:** TypeScript and JavaScript with React and Vue, from the interface to the Node.js backend
- **AI tools:** LLM agents, streaming chat, and MCP servers
- **Photonic chips:** PIC layout and FDTD simulation in Python

### Selected projects

- **[AgentPIC](https://github.com/xiaoyuy2906/AgentPIC)**: a design tool for photonic circuits, built so AI agents can use it. Give it a design file and it compiles the circuit, simulates it, tunes it to a target, draws the chip layout (GDS) and checks the result, including design rules and layout versus schematic. The core is TypeScript, with Zod schemas that validate every input and generate the matching Python models. The physics runs in Python, and it works over HTTP, MCP or the command line.
- **Tidy3D simulation**: 3D FDTD simulation with Tidy3D, verified against Ansys Lumerical.
- **[dogshit-coding-agent](https://github.com/xiaoyuy2906/dogshit-coding-agent)**: a coding agent for the terminal, written from scratch in TypeScript on the Anthropic SDK, with no agent framework. It streams replies, runs shell commands, edits files and asks before risky actions. It hands subtasks to subagents, loads skills on demand, compacts long conversations to stay within the context window, and remembers what matters across sessions. I keep updating and improving it with insights from [pi](https://github.com/earendil-works/pi).
- **[next-chatbot](https://github.com/xiaoyuy2906/next-chatbot)**: an AI chat app built with React 19, TypeScript, MobX and Tailwind CSS, with its own Express [backend](https://github.com/xiaoyuy2906/next-chatbot-backend). Replies stream in as they are written, each chat gets an automatic title, history is saved in the browser, and the model settings are adjustable.

### Tech

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Vue](https://img.shields.io/badge/Vue-4FC08D?logo=vuedotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

**Photonics:** GDSFactory · KLayout · Tidy3D · Ansys Lumerical · COMSOL

**Lab:** hands-on experience in cleanroom nanofabrication and measurement

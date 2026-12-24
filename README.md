# Parth Pancholi

Computer science student at **Vellore Institute of Technology** and quantitative developer at **Ksan Relay**.

I work where mathematics meets software. I write numerical engines from first principles, train models, and build the tools around them.

[Portfolio](https://parthpancholi.vercel.app) · [LinkedIn](https://linkedin.com/in/parthpancholi) · [Email](mailto:dev.parthpancholi@outlook.com)

## Selected work

### [Lexis](https://github.com/pizzaparth/lexis) · [website](https://pizzalexis.vercel.app)

Searches experimental data for the short equation behind it, then tries to prove that equation wrong. The genetic search is written from scratch on NumPy and uses physical units to rule out impossible formulas.

- Recovers the exact law in 91% of runs across 25 laws of physics on clean data, and in 77% with 10% noise.
- Labelled all 40 results from tables of pure noise as unsupported.

`Python` `NumPy` `FastAPI` `React`

### [Tensora](https://github.com/pizzaparth/tensora) · [website](https://pizzatensora.vercel.app)

A deep-learning framework written from scratch, with a Rust engine and a Python API. Tensors, automatic differentiation, matrix multiplication and convolution are all implemented in the project, with no `unsafe` code.

- Trains a small convolutional network to 98.6% on MNIST in under a minute on a laptop CPU.
- Checks every gradient against finite differences, and layers and optimizers against PyTorch.

`Rust` `Python` `PyO3`

### [Rivet](https://github.com/pizzaparth/rivet) · [website](https://pizzarivet.vercel.app)

Reads a repository and maps how every file, class and function depends on the rest. It finds call paths, import cycles, hotspots and unused code, from the terminal or a local dashboard.

- Includes CodeDNA, a small query language: `functions where complexity > 10 sort by churn`.
- Supports Python, JavaScript and TypeScript, and runs entirely on your own computer.

`Rust` `tree-sitter` `React` `Three.js`

### [UrbanFix](https://github.com/pizzaparth/urbanfix) · [DOI](https://doi.org/10.5281/zenodo.25037883)

A civic complaint platform. Citizens report potholes, litter and graffiti with a photo, a YOLOv8 model checks it, and ward staff take the complaint through to a public repair record.

- Covers the mobile app, REST API, trained models and research export.
- Archived on Zenodo as citable software.

`React Native` `Node.js` `MongoDB` `PyTorch` `YOLOv8`

### [Edge](https://github.com/pizzaparth/edge) · in development

A research lab for trading strategies. It proposes strategies, tests them on historical data, then tries hard to show that the good-looking ones are luck. It never places a trade.

- Has its own strategy language, in which looking into the future is a compile error.
- Counts every strategy it tries and raises the bar for significance to match.

`Rust` `WebAssembly`

## More projects

| Project | What it does | Built with |
|:--|:--|:--|
| [Suryastra](https://github.com/pizzaparth/suryastra) ([live](https://suryastra.vercel.app)) | Forecasts solar storms an hour ahead and warns rescue teams when NavIC positions become unreliable. Team project. | Python, XGBoost, LightGBM, Three.js |
| [State](https://github.com/pizzaparth/state) ([live](https://vectorstate.vercel.app)) | A kanban board that measures finished work. The demo runs Postgres inside the browser. | Next.js, TypeScript, PostgreSQL |
| [MxAiCombat](https://github.com/pizzaparth/MxAiCombat) | Labels off-road terrain pixel by pixel for an unmanned ground vehicle. Team project. | PyTorch, DINOv2, OpenCV, ESP32 |
| [StateGraph](https://github.com/pizzaparth/StateGraph) | Lays out decisions as a graph, with AI agents that research each branch. Team project. | React, TypeScript, Express, SQLite |
| [Tessera](https://github.com/pizzaparth/tessera) | Saves what you learn in AI chats as linked markdown notes. | React, TypeScript, Express |
| [Fourier image simulator](https://github.com/pizzaparth/fourier-image-decomposition-simulator) | Redraws any image as a chain of rotating circles. | Python, NumPy, OpenCV |

## Tools I use

| Area | Tools |
|:--|:--|
| Languages | Python, Rust, TypeScript, JavaScript, C, C++, Java, SQL |
| Machine learning | PyTorch, YOLOv8, XGBoost, LightGBM, Whisper, Ollama |
| Mathematics and simulation | NumPy, SciPy, OpenCV, Manim |
| Web and mobile | React, Next.js, React Native, Node.js, Express, FastAPI |
| Data and delivery | PostgreSQL, MongoDB, SQLite, Docker, GitHub Actions, Google Cloud |

## Background

- **Quantitative Developer**, Ksan Relay. Current.
- **AI/ML Intern**, AssistFlow Pvt. Ltd.
- **B.Tech in Computer Science and Engineering**, Vellore Institute of Technology, Bhopal. Since August 2025.
- **Winner**, GenAI Hackathon, and **Winner**, SOCF, GSOC Innovator Club.

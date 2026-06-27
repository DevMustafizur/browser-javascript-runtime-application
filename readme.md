# JavaScript Runtime

The **JavaScript Runtime** is the complete environment responsible for executing JavaScript code.

```text
JavaScript Runtime
│
├── V8 Engine
│   │
│   ├── Parser
│   │
│   ├── AST (Abstract Syntax Tree)
│   │
│   ├── Ignition (Interpreter)
│   │
│   ├── Create Execution Context
│   │     ├── Global Execution Context (GEC)
│   │     └── Function Execution Context (FEC)
│   │
│   ├── Call Stack
│   │
│   ├── Heap Memory
│   │
│   └── TurboFan (JIT Optimizer)
│
├── Event Loop
│
├── Microtask Queue
│
├── Task Queue (Macrotask Queue)
│
└── Browser Integration
    └── Blink / Web APIs
```


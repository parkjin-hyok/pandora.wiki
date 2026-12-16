<html>
<body>
<!--StartFragment--><h1><span>Pandora — System Architecture and Execution Model</span></h1><h2><span>1. Introduction</span></h2><p><span>Pandora is a modular, CLI-driven, multi-agent security assessment framework designed to coordinate specialized security operations through a centralized execution and policy-enforcement architecture.</span></p><p><span>The framework separates individual assessment responsibilities into independent agents. These agents operate within a shared engagement context and interact with centralized services responsible for orchestration, authorization, state management, workspace operations, and reporting.</span></p><p><span>Instead of implementing every security assessment capability inside a single execution component, Pandora provides a modular structure in which specialized agents can be developed, maintained, and extended independently.</span></p><p><span>The architecture is built around the following engineering objectives:</span></p><ul><li><p><span>Modular assessment execution.</span></p></li><li><p><span>Centralized orchestration.</span></p></li><li><p><span>Configurable engagement scope.</span></p></li><li><p><span>Policy-based authorization.</span></p></li><li><p><span>Human approval for configured high-risk operations.</span></p></li><li><p><span>Structured findings and evidence collection.</span></p></li><li><p><span>Persistent engagement state.</span></p></li><li><p><span>Extensible tool and plugin integration.</span></p></li><li><p><span>Consistent reporting across assessment modules.</span></p></li></ul><p><span>Pandora is an actively developed project. Its architecture contains implemented components alongside capabilities that remain under development.</span></p><div><hr></div><h2><span>2. Architectural Overview</span></h2><p><span>Pandora follows a layered architecture.</span></p><p><span>Each layer has a distinct responsibility, reducing unnecessary coupling between assessment logic, execution management, and supporting infrastructure.</span></p><h3><span>

### 2.1 Core Architectural Layers

- **Command-Line Interface:** Operator interaction and execution entrypoints.
- **Configuration:** Loading and interpreting engagement configuration.
- **Orchestration:** Agent initialization, scheduling, and execution coordination.
- **Agent System:** Specialized assessment operations.
- **Policy Engine:** Agent, action, and target authorization.
- **Approval Manager:** Interactive authorization of configured high-risk actions.
- **Core Services:** Workspace management, task queues, and plugin loading.
- **Tool Integration:** External utility execution and output parsing.
- **State Management:** Engagement targets, findings, and operational notes.
- **Storage:** JSON and SQLite persistence.
- **Reporting:** JSON, Markdown, and HTML report generation.

<!--EndFragment-->
</body>
</html>
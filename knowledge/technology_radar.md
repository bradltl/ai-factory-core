# Technology Radar

Use this inventory as a starting point. Existing project constraints take precedence. Record the rationale and evidence for new dependencies in the project.

## Adopt (Proven & Standardized)
These technologies are widely adopted across the ecosystem and should be chosen by default for new projects in their respective domains.

- **Languages**: 
  - `TypeScript/JavaScript` - Standard for front-end and full-stack web.
  - `Python` - Standard for data, ML, backend scripts, and RAG architectures.
  - `HTML/CSS` - Ubiquitous for UI.
- **Frameworks/Platforms**:
  - `Node.js` - Default JavaScript runtime.
  - `Docker` - Container option for services that benefit from packaging and isolation.
  - `Godot` (GDScript) - Default engine for 2D/3D games and interactive apps.

## Trial (Experimenting with Success)
Technologies that are showing great promise and have been integrated into multiple advanced projects.

- **MCP (Model Context Protocol)**
  - Heavily used in AI integrations.
  - Trial when tools need an interoperable interface and permissions can be scoped.
- **Go / Go Modules**
  - Used for performance-critical backends. Great for microservices.
- **Next.js & Lit (Web Components)**
  - Evaluate Next.js for full-stack React projects that need server rendering.
  - Lit is observed for lightweight, interoperable web components.
- **Cloud-Native Databases & Messaging**
  - Evaluate Spanner for distributed relational workloads and Pub/Sub for messaging.
  - Evaluate SQLite for local transactional state. Assess replication separately against recovery needs.

## Assess (Niche or Emerging)
Technologies used for specific use-cases that don't apply universally but require specialized knowledge.

- **C/C++**
  - Crucial for embedded systems firmware and low-level performance.
- **Unity / C#**
  - Used for robust 3D/physics simulations. Competing with Godot for game engine share.

## Hold (Avoid or Deprecate)
*(None explicitly identified in the scan, though older, unmaintained projects may naturally fall off.)*

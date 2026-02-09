---
name: ""
overview: ""
todos: []
isProject: false
---

# NestChain CLI - Cursor Development Plan

> A CLI tool that generates NestJS + LangChain boilerplate code with full interactive customization

## Project Overview

**Name:** `nestchain`  
**Purpose:** Generate LangChain/LangGraph code scaffolds for NestJS projects  
**Key Principle:** Pure code generation (no AI at runtime), generates stubs with TODOs

### Core Features

- Generate chains, agents, tools, and LangGraph workflows
- Work with existing NestJS projects or create new ones
- Full interactive customization at every level
- Preset system for saving/reusing configurations
- Auto-detect project structure and integrate seamlessly

---

## Tech Stack

| Category      | Technology        | Reason                            |
| ------------- | ----------------- | --------------------------------- |
| Runtime       | Node.js 20+       | LTS, native ESM                   |
| Language      | TypeScript 5.x    | Type safety                       |
| CLI Framework | Commander.js      | Industry standard, composable     |
| Prompts       | @inquirer/prompts | Modern, tree-shakeable            |
| Templating    | EJS               | Simple, logic in templates        |
| Code Mods     | ts-morph          | AST manipulation for NestJS files |
| Styling       | chalk + ora       | Colors and spinners               |
| Validation    | zod               | Config and input validation       |
| Testing       | vitest            | Fast, modern                      |
| Build         | tsup              | Fast bundling                     |

---

## Project Structure

```
nestchain/
├── src/
│   ├── index.ts                      # CLI entry point
│   ├── cli.ts                        # Commander setup
│   │
│   ├── commands/                     # CLI commands
│   │   ├── index.ts                  # Main menu command
│   │   ├── init.command.ts           # Create new project
│   │   ├── generate.command.ts       # Generate in existing project
│   │   ├── add.command.ts            # Add features/providers
│   │   ├── config.command.ts         # Global configuration
│   │   └── preset.command.ts         # Preset management
│   │
│   ├── generators/                   # Code generators
│   │   ├── base.generator.ts         # Abstract base class
│   │   ├── chain/
│   │   │   ├── chain.generator.ts
│   │   │   ├── chain.types.ts
│   │   │   └── templates/
│   │   │       ├── chain.service.ejs
│   │   │       ├── chain.controller.ejs
│   │   │       ├── chain.module.ejs
│   │   │       ├── dto.input.ejs
│   │   │       └── dto.output.ejs
│   │   ├── agent/
│   │   │   ├── agent.generator.ts
│   │   │   ├── agent.types.ts
│   │   │   └── templates/
│   │   │       ├── agent.service.ejs
│   │   │       ├── agent.controller.ejs
│   │   │       └── tool.ejs
│   │   ├── tool/
│   │   │   ├── tool.generator.ts
│   │   │   └── templates/
│   │   │       └── tool.ejs
│   │   ├── graph/
│   │   │   ├── graph.generator.ts
│   │   │   ├── graph.types.ts
│   │   │   └── templates/
│   │   │       ├── graph.service.ejs
│   │   │       ├── graph.controller.ejs
│   │   │       └── node.ejs
│   │   ├── provider/
│   │   │   ├── provider.generator.ts
│   │   │   └── templates/
│   │   │       ├── llm-config.service.ejs
│   │   │       ├── llm-config.module.ejs
│   │   │       └── providers/
│   │   │           ├── anthropic.ejs
│   │   │           ├── openai.ejs
│   │   │           └── bedrock.ejs
│   │   └── project/
│   │       ├── project.generator.ts
│   │       └── templates/
│   │           ├── main.ts.ejs
│   │           ├── app.module.ejs
│   │           ├── package.json.ejs
│   │           └── tsconfig.json.ejs
│   │
│   ├── prompts/                      # Interactive prompts
│   │   ├── prompt.types.ts           # Shared types
│   │   ├── prompt.utils.ts           # Helpers
│   │   ├── common/
│   │   │   ├── path.prompts.ts       # Path selection
│   │   │   ├── module.prompts.ts     # Module selection
│   │   │   └── confirm.prompts.ts    # Confirmations
│   │   ├── init/
│   │   │   ├── init.flow.ts          # Main init flow
│   │   │   ├── project.prompts.ts    # Project basics
│   │   │   ├── template.prompts.ts   # Template selection
│   │   │   ├── provider.prompts.ts   # LLM provider config
│   │   │   ├── vectorstore.prompts.ts
│   │   │   ├── memory.prompts.ts
│   │   │   ├── features.prompts.ts
│   │   │   └── codestyle.prompts.ts
│   │   ├── chain/
│   │   │   ├── chain.flow.ts
│   │   │   ├── chain-type.prompts.ts
│   │   │   ├── rag.prompts.ts
│   │   │   ├── output.prompts.ts
│   │   │   └── controller.prompts.ts
│   │   ├── agent/
│   │   │   ├── agent.flow.ts
│   │   │   ├── agent-type.prompts.ts
│   │   │   └── tools.prompts.ts
│   │   ├── graph/
│   │   │   ├── graph.flow.ts
│   │   │   ├── state.prompts.ts
│   │   │   ├── nodes.prompts.ts
│   │   │   └── edges.prompts.ts
│   │   └── schema/
│   │       └── schema-builder.prompts.ts  # Interactive schema builder
│   │
│   ├── detectors/                    # Project analysis
│   │   ├── detector.types.ts
│   │   ├── project.detector.ts       # Detect NestJS project
│   │   ├── module.detector.ts        # Find modules
│   │   ├── langchain.detector.ts     # Find LC setup
│   │   └── structure.detector.ts     # Analyze file structure
│   │
│   ├── modifiers/                    # Code modifications
│   │   ├── modifier.types.ts
│   │   ├── module.modifier.ts        # Update module files
│   │   ├── barrel.modifier.ts        # Update index.ts exports
│   │   └── package.modifier.ts       # Update package.json
│   │
│   ├── presets/                      # Preset system
│   │   ├── preset.types.ts
│   │   ├── preset.manager.ts         # CRUD operations
│   │   ├── preset.loader.ts          # Load from disk
│   │   └── defaults/                 # Built-in presets
│   │       ├── chatbot.preset.json
│   │       ├── agent.preset.json
│   │       └── rag.preset.json
│   │
│   ├── config/                       # CLI configuration
│   │   ├── config.types.ts
│   │   ├── config.manager.ts         # Global config
│   │   └── defaults.ts               # Default values
│   │
│   ├── utils/
│   │   ├── files.ts                  # File operations
│   │   ├── paths.ts                  # Path utilities
│   │   ├── package.ts                # package.json helpers
│   │   ├── naming.ts                 # Naming conventions
│   │   ├── logger.ts                 # Styled logging
│   │   └── spinner.ts                # Progress indicators
│   │
│   └── types/
│       ├── index.ts
│       ├── chain.types.ts
│       ├── agent.types.ts
│       ├── graph.types.ts
│       └── config.types.ts
│
├── templates/                        # Fallback templates (if not in generators)
├── test/
│   ├── generators/
│   ├── detectors/
│   ├── modifiers/
│   └── fixtures/                     # Sample NestJS projects for testing
│
├── .nestchainrc.schema.json          # Config file schema
├── package.json
├── tsconfig.json
├── tsup.config.ts
├── vitest.config.ts
└── README.md
```

---

## Development Phases

### Phase 1: Project Foundation

**Goal:** Basic CLI structure, project detection, and simple generation

#### Tasks

- **1.1 Initialize Project**
  - Set up package.json with correct metadata
  - Configure TypeScript with strict mode
  - Set up tsup for building
  - Configure vitest for testing
  - Add ESLint + Prettier
- **1.2 CLI Entry Point**
  - Create Commander.js setup in `cli.ts`
  - Implement main menu with @inquirer/prompts
  - Add version and help commands
  - Set up bin entry in package.json
- **1.3 Utility Modules**
  - `utils/logger.ts` - Chalk-based styled logging
  - `utils/spinner.ts` - Ora spinner wrapper
  - `utils/files.ts` - File read/write/copy operations
  - `utils/paths.ts` - Path resolution utilities
  - `utils/naming.ts` - kebab-case, PascalCase conversions
- **1.4 Project Detector**
  - Detect `nest-cli.json` presence
  - Parse `package.json` for project info
  - Find source root directory
  - Detect package manager (npm/yarn/pnpm/bun)

**Deliverable:** CLI that detects NestJS projects and displays project info

---

### Phase 2: Template System & Base Generator

**Goal:** EJS templating and abstract generator class

#### Tasks

- **2.1 Template Engine Setup**
  - Configure EJS with custom delimiters if needed
  - Create template loading utility
  - Build template rendering with context
- **2.2 Base Generator Class**
  ```typescript
  abstract class BaseGenerator {
    abstract name: string;
    abstract generate(config: GeneratorConfig): Promise<GeneratedFile[]>;
    protected render(template: string, context: object): string;
    protected async writeFiles(files: GeneratedFile[]): Promise<void>;
  }
  ```
- **2.3 Generated File Types**
  ```typescript
  interface GeneratedFile {
    path: string;
    content: string;
    action: "create" | "modify" | "skip";
  }
  ```
- **2.4 Preview System**
  - Display file tree of what will be generated
  - Show file content preview with syntax highlighting
  - Pagination for long files

**Deliverable:** Working template system with preview capability

---

### Phase 3: Module Detector & Modifier

**Goal:** Detect existing modules and modify them programmatically

#### Tasks

- **3.1 Module Detector**
  - Scan for `*.module.ts` files
  - Parse module metadata (imports, providers, controllers)
  - Build module dependency graph
  - Find related services/controllers
- **3.2 LangChain Detector**
  - Check for @langchain/ packages in dependencies
  - Find existing chain/agent files
  - Detect LLM config services
  - Find vector store setups
- **3.3 Module Modifier (ts-morph)**
  - Add imports to module files
  - Add providers to @Module decorator
  - Add controllers to @Module decorator
  - Update barrel exports (index.ts)
- **3.4 Package Modifier**
  - Add dependencies to package.json
  - Update .env.example with new variables
  - Preserve formatting and comments

**Deliverable:** Can detect project structure and safely modify module files

---

### Phase 4: Chain Generator

**Goal:** Full chain generation with all options

#### Tasks

- **4.1 Chain Prompts Flow**
  - Chain name input
  - Chain type selection (RAG, Conversational, Sequential, etc.)
  - Location selection (new module vs existing)
  - Component selection (controller, DTOs, tests)
- **4.2 Chain Type-Specific Prompts**
  - RAG: retriever config, k value, reranking
  - Conversational: memory type, history limit
  - Sequential: step definitions
  - Router: route conditions
- **4.3 Output Schema Builder**
  - Interactive field addition
  - Type selection (string, number, array, object)
  - Required/optional toggle
  - Zod schema generation
- **4.4 Chain Templates**
  - `chain.service.ejs` - Injectable chain wrapper
  - `chain.controller.ejs` - REST endpoints
  - `dto.input.ejs` - Input validation
  - `dto.output.ejs` - Output type
  - `chain.spec.ejs` - Unit tests
- **4.5 Chain Generator Implementation**
  - Combine prompts → config
  - Render templates with config
  - Modify parent module
  - Output summary

**Deliverable:** `nestchain g chain` fully working

---

### Phase 5: Agent Generator

**Goal:** Agent generation with tool scaffolding

#### Tasks

- **5.1 Agent Prompts Flow**
  - Agent name and type (ReAct, Functions, XML)
  - Tool stub creation
  - Tool details (name, description)
  - Max iterations config
- **5.2 Tool Generator**
  - Standalone tool generation
  - Tool schema builder
  - Multiple tools at once
- **5.3 Agent Templates**
  - `agent.service.ejs` - Agent executor wrapper
  - `agent.controller.ejs` - Endpoints
  - `tool.ejs` - DynamicStructuredTool template
- **5.4 Agent Generator Implementation**
  - Generate agent service
  - Generate tool stubs
  - Wire up in module

**Deliverable:** `nestchain g agent` and `nestchain g tool` working

---

### Phase 6: LangGraph Generator

**Goal:** State machine workflow generation

#### Tasks

- **6.1 Graph Prompts Flow**
  - Graph name and pattern selection
  - State field builder (interactive)
  - Node definition (name, type, description)
  - Edge definition (conditions, routing)
- **6.2 State Builder**
  - Add state fields interactively
  - Reducer selection (overwrite, append, custom)
  - Generate TypeScript Annotation
- **6.3 Node Builder**
  - Node types (LLM, tool, human, function)
  - Node implementation stubs
- **6.4 Edge Builder**
  - Direct edges
  - Conditional edges with routing logic
  - Visual edge map preview (ASCII)
- **6.5 Graph Templates**
  - `graph.service.ejs` - StateGraph wrapper
  - `graph.controller.ejs` - Endpoints
  - `node.ejs` - Individual node classes
- **6.6 Checkpointing Options**
  - Memory, Redis, Postgres options
  - Thread ID configuration

**Deliverable:** `nestchain g graph` fully working

---

### Phase 7: Provider Generator

**Goal:** LLM provider configuration setup

#### Tasks

- **7.1 Provider Prompts**
  - Provider selection (Anthropic, OpenAI, Bedrock, etc.)
  - Model defaults
  - Configuration style (env-based vs static)
- **7.2 Provider Templates**
  - `llm-config.service.ejs` - Factory service
  - `llm-config.module.ejs` - Config module
  - Provider-specific configs
- **7.3 Multi-Provider Support**
  - Fallback configuration
  - Provider switching

**Deliverable:** `nestchain add provider` working

---

### Phase 8: New Project Scaffolding

**Goal:** Create complete new NestJS + LangChain projects

#### Tasks

- **8.1 Init Command Flow**
  - Project location selection
  - Template selection (Chatbot, Agent, Pipeline, etc.)
  - Full provider/feature configuration
  - Code style preferences
- **8.2 Project Templates**
  - `main.ts.ejs`
  - `app.module.ejs`
  - `package.json.ejs`
  - `tsconfig.json.ejs`
  - `.env.example.ejs`
  - `README.md.ejs`
- **8.3 Template-Specific Scaffolds**
  - Chatbot: chat module with RAG chain
  - Agent: agent module with tool stubs
  - Pipeline: document processing setup
  - Multi-Agent: LangGraph orchestration
- **8.4 Post-Generation**
  - Run package manager install (optional)
  - Initialize git (optional)
  - Display next steps

**Deliverable:** `nestchain init` creates working project

---

### Phase 9: Preset System

**Goal:** Save and reuse configurations

#### Tasks

- **9.1 Preset Types**
  ```typescript
  interface Preset {
    name: string;
    description: string;
    version: string;
    config: Partial<ProjectConfig>;
  }
  ```
- **9.2 Preset Manager**
  - Save preset to global/local location
  - Load preset by name
  - List available presets
  - Delete presets
- **9.3 Preset Commands**
  - `nestchain preset list`
  - `nestchain preset save <name>`
  - `nestchain preset delete <name>`
  - `nestchain preset export <name> <file>`
  - `nestchain preset import <file>`
- **9.4 Apply Preset with Overrides**
  - Load preset
  - Allow selective override
  - Merge with user input
- **9.5 Built-in Presets**
  - `chatbot` - RAG chatbot defaults
  - `agent` - Tool-using agent defaults
  - `minimal` - Bare minimum setup

**Deliverable:** Full preset system working

---

### Phase 10: Global Configuration

**Goal:** User-level defaults and settings

#### Tasks

- **10.1 Config File Location**
  - `~/.nestchainrc` (global)
  - `.nestchainrc` (project-level)
  - Config schema validation
- **10.2 Config Manager**
  - Read/write config
  - Merge global + project config
  - Environment variable overrides
- **10.3 Config Command**
  - `nestchain config` - Interactive config editor
  - `nestchain config set <key> <value>`
  - `nestchain config get <key>`
  - `nestchain config list`
- **10.4 Configurable Defaults**
  - Default package manager
  - Default LLM provider/model
  - Default features
  - Template paths

**Deliverable:** Global configuration working

---

### Phase 11: Polish & DX

**Goal:** Excellent developer experience

#### Tasks

- **11.1 Error Handling**
  - Friendly error messages
  - Suggestions for common issues
  - Recovery options
- **11.2 Help System**
  - Detailed help for each command
  - Examples in help text
  - `--help` flags everywhere
- **11.3 Verbose/Debug Mode**
  - `--verbose` flag for detailed output
  - `--debug` for troubleshooting
  - `--dry-run` to preview without writing
- **11.4 Quick Mode**
  - `--quick` / `-q` for minimal prompts
  - `--yes` / `-y` for non-interactive
  - All options as CLI flags
- **11.5 Update Checker**
  - Check for new versions
  - Notify user of updates

**Deliverable:** Production-ready CLI experience

---

### Phase 12: Testing & Documentation

**Goal:** Comprehensive tests and docs

#### Tasks

- **12.1 Unit Tests**
  - Test each generator
  - Test detectors
  - Test modifiers
  - Test prompt flows
- **12.2 Integration Tests**
  - Test full command flows
  - Test with fixture projects
  - Test preset system
- **12.3 E2E Tests**
  - Generate project and verify it builds
  - Generate chain and verify it compiles
- **12.4 Documentation**
  - README with quick start
  - Full command reference
  - Template customization guide
  - Contributing guide

**Deliverable:** Well-tested, documented CLI

---

## File-by-File Implementation Guide

### Core Files

#### `src/index.ts`

```typescript
#!/usr/bin/env node
import { run } from "./cli";
run(process.argv);
```

#### `src/cli.ts`

- Import Commander
- Set up program with name, version, description
- Register all commands
- Parse argv

#### `src/commands/index.ts`

- Main menu when no command specified
- Use @inquirer/select for menu
- Route to appropriate command

#### `src/commands/generate.command.ts`

- `nestchain generate <type> [name]`
- Subcommands: chain, agent, tool, graph
- Each calls respective generator

---

### Generator Implementation Pattern

Each generator follows this pattern:

```typescript
// src/generators/chain/chain.generator.ts
import { BaseGenerator } from "../base.generator";
import { ChainConfig, ChainType } from "./chain.types";
import { runChainPrompts } from "../../prompts/chain/chain.flow";

export class ChainGenerator extends BaseGenerator {
  name = "chain";

  async generate(options: { name?: string; projectPath: string }) {
    // 1. Run interactive prompts
    const config = await runChainPrompts(options);

    // 2. Prepare template context
    const context = this.buildContext(config);

    // 3. Render templates
    const files = await this.renderTemplates(context);

    // 4. Preview and confirm
    const confirmed = await this.previewAndConfirm(files);
    if (!confirmed) return;

    // 5. Write files
    await this.writeFiles(files);

    // 6. Modify parent module
    await this.updateParentModule(config);

    // 7. Show summary
    this.showSummary(files, config);
  }
}
```

---

### Prompt Flow Pattern

```typescript
// src/prompts/chain/chain.flow.ts
import { ChainConfig } from "../../generators/chain/chain.types";
import { askChainName } from "./chain-name.prompts";
import { askChainType } from "./chain-type.prompts";
import { askRagOptions } from "./rag.prompts";
import { askLocation } from "../common/path.prompts";

export async function runChainPrompts(options: {
  name?: string;
  projectPath: string;
}): Promise<ChainConfig> {
  const name = options.name ?? (await askChainName());
  const type = await askChainType();

  let typeConfig = {};
  if (type === "rag") {
    typeConfig = await askRagOptions();
  }

  const location = await askLocation(options.projectPath);
  const components = await askComponents();

  const customize = await confirm({ message: "Customize further?" });
  if (customize) {
    // Deep customization prompts
  }

  return {
    name,
    type,
    ...typeConfig,
    location,
    components,
  };
}
```

---

## Key Dependencies

```json
{
  "dependencies": {
    "commander": "^12.0.0",
    "@inquirer/prompts": "^5.0.0",
    "ejs": "^3.1.10",
    "ts-morph": "^22.0.0",
    "chalk": "^5.3.0",
    "ora": "^8.0.0",
    "zod": "^3.23.0",
    "fs-extra": "^11.2.0",
    "glob": "^10.3.0"
  },
  "devDependencies": {
    "typescript": "^5.4.0",
    "tsup": "^8.0.0",
    "vitest": "^1.5.0",
    "@types/node": "^20.0.0",
    "@types/ejs": "^3.1.5",
    "@types/fs-extra": "^11.0.4",
    "eslint": "^8.57.0",
    "prettier": "^3.2.0"
  }
}
```

---

## Template Examples

### Chain Service Template

```ejs
// <%= path %>
import { Injectable } from '@nestjs/common';
<% if (type === 'rag') { %>
import { RunnableSequence, RunnablePassthrough } from '@langchain/core/runnables';
<% } else { %>
import { RunnableSequence } from '@langchain/core/runnables';
<% } %>
import { StringOutputParser } from '@langchain/core/output_parsers';
import { ChatPromptTemplate<% if (includeHistory) { %>, MessagesPlaceholder<% } %> } from '@langchain/core/prompts';
<% if (llmConfigService) { %>
import { <%= llmConfigService.className %> } from '<%= llmConfigService.importPath %>';
<% } %>
import { <%= inputDtoName %>, <%= outputDtoName %> } from '<%= dtoImportPath %>';

@Injectable()
export class <%= className %> {
  private chain: RunnableSequence;

  constructor(
<% if (llmConfigService) { %>
    private readonly llmConfig: <%= llmConfigService.className %>,
<% } %>
    // TODO: Inject your dependencies
<% if (type === 'rag') { %>
    // private readonly vectorStore: VectorStoreService,
<% } %>
  ) {
    this.chain = this.buildChain();
  }

  private buildChain(): RunnableSequence {
<% if (llmConfigService) { %>
    const llm = this.llmConfig.getModel();
<% } else { %>
    // TODO: Initialize your LLM
    // const llm = new ChatAnthropic({ model: 'claude-sonnet-4-20250514' });
<% } %>

    const prompt = ChatPromptTemplate.fromMessages([
      ['system', `<%= systemPrompt %>`],
<% if (includeHistory) { %>
      new MessagesPlaceholder('history'),
<% } %>
      ['human', '{<%= inputVariable %>}'],
    ]);

    return RunnableSequence.from([
<% if (type === 'rag') { %>
      {
        context: () => {
          // TODO: Implement retrieval
          return 'No context - implement retriever';
        },
        <%= inputVariable %>: new RunnablePassthrough(),
<% if (includeHistory) { %>
        history: () => [],
<% } %>
      },
<% } %>
      prompt,
      llm,
<% if (outputType === 'string') { %>
      new StringOutputParser(),
<% } else { %>
      // TODO: Add structured output parser
<% } %>
    ]);
  }

  async invoke(input: <%= inputDtoName %>): Promise<<%= outputDtoName %>> {
    const result = await this.chain.invoke(input.<%= inputVariable %>);
    return {
      <%= outputField %>: result,
<% if (type === 'rag') { %>
      sources: [], // TODO: Populate from retriever
<% } %>
    };
  }

<% if (streaming) { %>
  async *stream(input: <%= inputDtoName %>): AsyncGenerator<string> {
    const stream = await this.chain.stream(input.<%= inputVariable %>);
    for await (const chunk of stream) {
      yield chunk;
    }
  }
<% } %>
}
```

---

## Testing Strategy

### Unit Test Example

```typescript
// test/generators/chain.generator.test.ts
import { describe, it, expect, vi } from "vitest";
import { ChainGenerator } from "../../src/generators/chain/chain.generator";

describe("ChainGenerator", () => {
  it("should generate chain files", async () => {
    const generator = new ChainGenerator();
    const config = {
      name: "product-search",
      type: "rag",
      // ...
    };

    const files = await generator.renderTemplates(config);

    expect(files).toHaveLength(4);
    expect(files[0].path).toContain("product-search.chain.ts");
    expect(files[0].content).toContain("ProductSearchChain");
  });
});
```

### Fixture Projects

Create sample NestJS projects in `test/fixtures/` for integration testing:

- `empty-nest/` - Fresh NestJS project
- `with-langchain/` - Project with existing LC setup
- `complex-structure/` - Multi-module project

---

## CLI Usage Examples

```bash
# Interactive mode (default)
nestchain

# Generate chain in existing project
nestchain g chain
nestchain g chain product-search
nestchain g chain product-search --type=rag

# Generate agent
nestchain g agent support --tools=3

# Generate LangGraph workflow
nestchain g graph order-workflow

# Add provider to existing project
nestchain add provider anthropic

# Create new project
nestchain init
nestchain init my-ai-api --template=chatbot

# Use preset
nestchain init --preset=enterprise-chatbot
nestchain g chain --preset=rag-default

# Quick mode (minimal prompts)
nestchain g chain my-chain -q

# Non-interactive
nestchain g chain my-chain --type=rag --path=src/ai --yes

# Configuration
nestchain config
nestchain config set defaultProvider anthropic

# Presets
nestchain preset list
nestchain preset save my-setup
```

---

## Success Criteria

### Phase 1-4 (MVP)

- `nestchain g chain` generates working chain in existing NestJS project
- Detects project structure correctly
- Modifies module files safely
- Interactive prompts work smoothly

### Phase 5-8 (Feature Complete)

- All generators (chain, agent, tool, graph) working
- `nestchain init` creates working projects
- Provider setup generation working

### Phase 9-12 (Production Ready)

- Preset system fully functional
- Global config working
- 80%+ test coverage
- Published to npm

---

## Notes for Cursor

1. **Start with Phase 1** - Get the foundation right
2. **Test each phase** before moving on
3. **Use fixtures** for testing with real NestJS projects
4. **Keep templates simple** - Use EJS partials for shared code
5. **ts-morph is tricky** - Test module modifications thoroughly
6. **Prompts are UX** - Make them feel polished and helpful

---

## Resources

- [Commander.js docs](https://github.com/tj/commander.js)
- [@inquirer/prompts docs](https://github.com/SBoudrias/Inquirer.js)
- [ts-morph docs](https://ts-morph.com/)
- [LangChain.js docs](https://js.langchain.com/)
- [LangGraph.js docs](https://langchain-ai.github.io/langgraphjs/)
- [NestJS docs](https://docs.nestjs.com/)

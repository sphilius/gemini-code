# CLAUDE.md - AI Assistant Guide for Gemini Code

This document provides comprehensive guidance for AI assistants (like Claude, GPT, etc.) working with the Gemini Code codebase. It explains the architecture, conventions, and best practices to follow when contributing to or modifying this project.

## Project Overview

**Gemini Code** is an AI coding assistant CLI tool powered by Google's Gemini models (primarily Gemini 2.5 Pro). It provides an interactive terminal interface with automatic tool usage capabilities for file operations, code analysis, testing, and more.

### Key Features
- Interactive chat sessions in the terminal
- Native Gemini function calling for reliable tool execution
- Persistent conversation history with context management
- Rich terminal output using the Rich library
- Extensive tool suite for file operations, testing, quality checks, and more
- Model selection and configuration management

### Technology Stack
- **Language**: Python 3.9+
- **LLM Provider**: Google Generative AI (Gemini models)
- **CLI Framework**: Click
- **Terminal UI**: Rich (for markdown rendering and panels)
- **User Input**: Questionary (for interactive prompts)
- **Configuration**: PyYAML
- **Token Counting**: tiktoken

## Repository Structure

```
gemini-code/
├── src/
│   └── gemini_cli/
│       ├── __init__.py
│       ├── main.py              # CLI entry point, session management
│       ├── config.py            # Configuration management
│       ├── utils.py             # Utility functions (token counting, etc.)
│       ├── models/
│       │   ├── __init__.py
│       │   └── gemini.py        # Gemini model integration & agentic loop
│       └── tools/
│           ├── __init__.py      # Tool registration
│           ├── base.py          # BaseTool abstract class
│           ├── file_tools.py    # ViewTool, EditTool, GrepTool, GlobTool
│           ├── directory_tools.py   # LsTool, CreateDirectoryTool
│           ├── system_tools.py  # BashTool
│           ├── quality_tools.py # LinterCheckerTool, FormatterTool
│           ├── test_runner.py   # TestRunnerTool
│           ├── tree_tool.py     # TreeTool
│           ├── task_complete_tool.py  # TaskCompleteTool
│           └── summarizer_tool.py     # SummarizeCodeTool
├── dist/                        # Distribution packages
├── test_dir/                    # Test directory for development
├── pyproject.toml               # Project configuration & dependencies
├── README.md                    # User-facing documentation
├── INSTALL.md                   # Installation instructions
├── CLAUDE.md                    # This file
└── brainstorm.md                # Design notes and ideas

```

## Core Architecture

### 1. Main Entry Point (`main.py`)

**Responsibilities:**
- CLI command parsing using Click
- Welcome message and ASCII art display
- Configuration loading
- Interactive session initialization
- Command routing (`/help`, `/exit`, etc.)

**Key Functions:**
- `cli()`: Main Click group for command routing
- `start_interactive_session()`: Initializes and runs the chat loop
- `setup()`: API key configuration
- `set_default_model()`: Model preference management
- `list_models()`: Display available Gemini models

**Constants:**
- `DEFAULT_MODEL`: "gemini-2.5-pro-exp-03-25"
- `CONTEXT_SETTINGS`: Click context configuration
- `GEMINI_CODE_ART`: ASCII art banner

### 2. Configuration System (`config.py`)

**Location:** `~/.config/gemini-code/config.yaml`

**Config Structure:**
```yaml
api_keys:
  google: "YOUR_API_KEY"
default_model: "models/gemini-2.5-pro-exp-03-25"
settings:
  max_tokens: 1000000
  temperature: 0.7
  token_warning_threshold: 800000
  auto_compact_threshold: 950000
```

**Key Methods:**
- `get_api_key(provider)`: Retrieve API key
- `set_api_key(provider, key)`: Store API key
- `get_default_model()`: Get default model name
- `set_default_model(model)`: Set default model
- `get_setting(setting, default)`: Retrieve configuration value

### 3. Gemini Model Integration (`models/gemini.py`)

This is the **core of the application** and implements the agentic loop.

**Key Components:**

#### GeminiModel Class
- **Initialization**: Configures the Gemini API, sets up tools, and initializes conversation history
- **System Instruction**: Comprehensive prompt that guides the model's behavior
- **Function Calling**: Uses Gemini's native function calling for tool execution
- **Agentic Loop**: Iterative process of generating responses and executing tools

**Important Constants:**
- `MAX_AGENT_ITERATIONS`: 10 (prevents infinite loops)
- `FALLBACK_MODEL`: "gemini-1.5-pro-latest"
- `CONTEXT_TRUNCATION_THRESHOLD_TOKENS`: 800,000

**Key Methods:**
- `generate(prompt)`: Main entry point for processing user input
- `_initialize_model_instance()`: Creates GenerativeModel instance
- `_create_tool_definitions()`: Generates FunctionDeclaration objects
- `_create_system_prompt()`: Builds the system instruction
- `_manage_context_window()`: Handles context truncation
- `_execute_tool_call()`: Executes a single tool and handles errors

#### Agentic Loop Flow

The `generate()` method implements a sophisticated multi-step process:

1. **Mandatory Orientation**: Always runs `ls` tool to get directory context
2. **User Input Preparation**: Combines orientation context with user request
3. **Iterative Agent Loop**:
   - Send request to Gemini with available tools
   - Process response (text or function calls)
   - Execute requested tools
   - Add results back to history
   - Continue until completion or max iterations reached
4. **Response Assembly**: Combines all text parts into final response
5. **Error Handling**: Graceful degradation on tool failures

**Critical Pattern**: The model maintains **persistent chat history** across all user turns, building up context over the session.

### 4. Tool System Architecture

#### BaseTool Abstract Class (`tools/base.py`)

All tools inherit from `BaseTool` and must implement:

**Required Attributes:**
- `name`: Tool identifier (string)
- `description`: Tool purpose and usage instructions (string)

**Required Methods:**
- `execute(*args, **kwargs)`: Core tool logic

**Class Method:**
- `get_function_declaration()`: Auto-generates Gemini FunctionDeclaration from `execute()` signature using Python introspection

**Type Mapping:**
- `str` → "string"
- `int` → "integer"
- `float` → "number"
- `bool` → "boolean"
- `list` → "array"
- `dict` → "object"

#### Tool Registration (`tools/__init__.py`)

**AVAILABLE_TOOLS Dictionary:**
Maps tool names to tool classes. Tools are conditionally registered based on successful imports.

**Core Tools (Always Available):**
- `view`: ViewTool - View file contents with offset/limit
- `edit`: EditTool - Create or modify files
- `ls`: LsTool - List directory contents
- `grep`: GrepTool - Search file contents
- `glob`: GlobTool - Find files by pattern
- `create_directory`: CreateDirectoryTool - Create directories
- `tree`: TreeTool - Display directory tree
- `task_complete`: TaskCompleteTool - Signal task completion

**Conditional Tools:**
- `bash`: BashTool - Execute shell commands
- `linter_checker`: LinterCheckerTool - Run code linters
- `formatter`: FormatterTool - Format code
- `test_runner`: TestRunnerTool - Execute tests (pytest, etc.)

**get_tool(name)**: Returns instantiated tool instance (except for special cases like `summarize_code`)

#### Tool Implementation Patterns

**File Tools** (`file_tools.py`):
- `ViewTool`: Reads files with line numbers; suggests `summarize_code` for large files
- `EditTool`: Supports full content replacement or string substitution
- `GrepTool`: Pattern-based content search
- `GlobTool`: Pattern-based file discovery

**Directory Tools** (`directory_tools.py`):
- `LsTool`: Lists directory contents with formatting
- `CreateDirectoryTool`: Creates directories with parents

**System Tools** (`system_tools.py`):
- `BashTool`: Executes arbitrary bash commands with timeout protection

**Quality Tools** (`quality_tools.py`):
- `LinterCheckerTool`: Runs linters (configurable per language)
- `FormatterTool`: Applies code formatters

**Test Runner** (`test_runner.py`):
- `TestRunnerTool`: Executes test frameworks with configurable commands

### 5. Utilities (`utils.py`)

**Key Functions:**
- `count_tokens(text, model_name)`: Uses tiktoken to estimate token count
- Other helper functions for formatting and processing

## Development Workflow

### Adding a New Tool

1. **Create Tool Class** in appropriate file under `src/gemini_cli/tools/`:
   ```python
   from .base import BaseTool

   class MyNewTool(BaseTool):
       name = "my_tool"
       description = "Clear description of what this tool does"

       def execute(self, param1: str, param2: int = 0) -> str:
           """Implementation with type hints for auto-schema generation"""
           try:
               # Tool logic here
               return "Success message or result"
           except Exception as e:
               return f"Error: {str(e)}"
   ```

2. **Register Tool** in `tools/__init__.py`:
   ```python
   from .my_module import MyNewTool

   AVAILABLE_TOOLS = {
       # ... existing tools
       "my_tool": MyNewTool,
   }
   ```

3. **The tool is automatically available** to the Gemini model via function calling

### Modifying the System Prompt

The system prompt is in `models/gemini.py` in the `_create_system_prompt()` method. It's a comprehensive multi-section prompt that:
- Defines the assistant's role and capabilities
- Lists available tools with descriptions
- Provides workflow guidance (Analyze → Plan → Execute → Verify → Summarize)
- Includes examples of tool usage
- Sets behavior expectations

**When modifying:**
- Keep it comprehensive but concise
- Use clear, actionable language
- Include examples for complex patterns
- Test thoroughly as it significantly impacts model behavior

### Updating Dependencies

Dependencies are managed in `pyproject.toml`:

```toml
dependencies = [
    "google-generativeai>=0.5.0",
    "click>=8.0",
    "rich>=13.0",
    "PyYAML>=6.0",
    "tiktoken>=0.6.0",
    "questionary>=2.0.0",
]
```

After modifying, update the installation:
```bash
pip install -e .
```

### Version Bumping

Version is in `pyproject.toml`:
```toml
[project]
name = "gemini-code"
version = "0.1.106"
```

Follow semantic versioning:
- **Patch** (0.1.X): Bug fixes, minor tweaks
- **Minor** (0.X.0): New features, non-breaking changes
- **Major** (X.0.0): Breaking changes

## Code Conventions

### Python Style
- **PEP 8** compliant
- **Type hints** for function parameters and return values
- **Docstrings** for all public classes and methods
- **Logging** using Python's `logging` module

### Logging Levels
- `DEBUG`: Detailed diagnostic information
- `INFO`: General informational messages
- `WARNING`: Warning messages for recoverable issues
- `ERROR`: Error messages for failures

Set log level via environment variable:
```bash
export LOG_LEVEL=DEBUG
gemini
```

### Error Handling
- **Always catch exceptions** in tool execution
- **Return error messages** as strings (don't raise in tools)
- **Log errors** with `exc_info=True` for stack traces
- **Graceful degradation** - continue operation when possible

### File Operations
- **Use absolute paths** via `os.path.abspath()`
- **Expand user paths** with `os.path.expanduser()`
- **Validate paths** to prevent directory traversal attacks
- **Handle encoding** with `encoding='utf-8', errors='ignore'`

## Testing Strategy

Currently, testing is manual. Future improvements should include:

1. **Unit Tests**: Test individual tools in isolation
2. **Integration Tests**: Test tool execution within the model loop
3. **End-to-End Tests**: Full conversation scenarios
4. **Mock Gemini API**: Avoid API costs during testing

Test directory available at: `/test_dir/`

## Common Patterns

### Tool Execution Pattern

```python
def execute(self, param: str) -> str:
    """Execute with error handling"""
    try:
        # Validate input
        if not param:
            return "Error: param is required"

        # Perform operation
        result = some_operation(param)

        # Return success message
        return f"Success: {result}"

    except Exception as e:
        log.error(f"Error in tool: {e}", exc_info=True)
        return f"Error: {str(e)}"
```

### Console Output Pattern

```python
from rich.console import Console

console = Console()

# Status messages
console.print("[yellow]Processing...[/yellow]")

# Success messages
console.print("[green]✓ Operation completed[/green]")

# Error messages
console.print("[bold red]Error:[/bold red] Something went wrong")

# Formatted panels
from rich.panel import Panel
console.print(Panel("Content", title="Title", border_style="blue"))
```

### Configuration Access Pattern

```python
from .config import Config

config = Config()
api_key = config.get_api_key("google")
model = config.get_default_model()
```

## Best Practices for AI Assistants

### When Making Changes

1. **Read relevant files first** using the Read tool
2. **Understand the context** before modifying
3. **Follow existing patterns** in the codebase
4. **Test changes** if possible
5. **Update documentation** if behavior changes
6. **Maintain backwards compatibility** when possible

### When Adding Features

1. **Check if similar functionality exists** - avoid duplication
2. **Follow the tool pattern** for new capabilities
3. **Add appropriate logging** for debugging
4. **Handle errors gracefully** with user-friendly messages
5. **Update help text** in `show_help()` if needed

### When Debugging

1. **Check logs** - set `LOG_LEVEL=DEBUG`
2. **Verify configuration** - check `~/.config/gemini-code/config.yaml`
3. **Test tools independently** - create test scripts in `test_dir/`
4. **Review recent changes** - use git history
5. **Check API quotas** - Gemini API may have rate limits

### When Refactoring

1. **Preserve existing behavior** - don't break user workflows
2. **Update all references** - search codebase for dependencies
3. **Test thoroughly** - verify all affected code paths
4. **Update comments and docstrings** - keep documentation current
5. **Consider migration path** - for config format changes, etc.

## Security Considerations

### API Key Storage
- Keys stored in `~/.config/gemini-code/config.yaml`
- File permissions should be user-only (600)
- Never log or expose API keys in output

### Path Validation
- Always validate file paths to prevent traversal attacks
- Check for `..` in path components
- Use `os.path.abspath()` to resolve to canonical paths

### Command Execution
- BashTool executes arbitrary commands - use with caution
- Consider adding command whitelisting/blacklisting
- Log all executed commands for audit trail

## Known Issues and Limitations

1. **No persistent conversation storage** - history lost on exit
2. **Limited context window management** - basic truncation only
3. **No multi-turn task planning** - relies on model's planning
4. **Tool execution is synchronous** - no parallel execution
5. **Error recovery is basic** - some failures stop iteration

## Future Enhancements (from brainstorm.md)

1. **Multi-model support** - OpenAI, Anthropic Claude
2. **Enhanced context management** - `/compact` command with summarization
3. **Session persistence** - Save/load conversation history
4. **Plugin system** - User-defined custom tools
5. **Codebase indexing** - Better context for large projects
6. **Streaming responses** - Real-time output for long responses
7. **Improved testing** - Comprehensive test suite

## Resources

- **Repository**: https://github.com/raizamartin/gemini-code
- **PyPI Package**: https://pypi.org/project/gemini-code/
- **Gemini API Docs**: https://ai.google.dev/docs
- **Rich Library**: https://rich.readthedocs.io/
- **Click Documentation**: https://click.palletsprojects.com/

## Quick Reference

### File Locations
- **Source Code**: `/src/gemini_cli/`
- **Configuration**: `~/.config/gemini-code/config.yaml`
- **Entry Point**: `src/gemini_cli/main.py`
- **Tool Registry**: `src/gemini_cli/tools/__init__.py`
- **Main Agent Loop**: `src/gemini_cli/models/gemini.py`

### Key Commands
```bash
# Install from source
pip install -e .

# Run with default model
gemini

# Run with specific model
gemini --model gemini-1.5-pro-latest

# Setup API key
gemini setup YOUR_API_KEY

# List available models
gemini list-models

# Set default model
gemini set-default-model models/gemini-2.5-pro-exp-03-25

# Enable debug logging
LOG_LEVEL=DEBUG gemini
```

### Interactive Commands
- `/help` - Show help information
- `/exit` - Exit the session
- `Ctrl+C` - Interrupt current operation or exit

---

**Version**: 0.1.106
**Last Updated**: 2025-11-16
**Maintained By**: Raiza Martin (raiza@huxe.ai)

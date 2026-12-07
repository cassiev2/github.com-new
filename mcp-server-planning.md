```markdown
# MCP Server Planning: Window Advice API

## a. Underlying API Selection

### Purpose and Suitability for AI
This API is well suited to an AI because it takes one straightforward call, which returns a determination based on weather data: whether to leave the windows open or closed. Because the scope is limited and the decision is not critical, handing it to an AI is low risk.

### Resource Identification
Each resource has its own address. /api/window-advice returns the advice for a given period. /api/rules is the collection of rules: GET lists them and POST adds one. /api/rules/{id} is a single rule: GET reads it, PUT updates it and DELETE removes it.

### Statelessness
Each request is stateless: the caller passes the period (day or night) in the request, and the server fetches current weather fresh, keeping no memory of earlier calls.

## b. MCP Capability Mapping
### Tools
### Resources
### Prompts
### MCP Protocol Principles (JSON-RPC and Transport)

## c. Interaction Data Flow
### Decorator Implementation Details
### Dynamic Context and Error Handling

## d. Prompt Context and Parameter Extraction
### Resource Safety

## e. Technology Stack

## f. Implementation Steps
```

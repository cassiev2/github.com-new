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
#### get_window_advice
Returns the window decision for a time period.
- **Parameters:** `period` (string: "day" or "night")
- **Returns:** the decision (open or closed), the reason built from the rules that fired, and the period the answer covers

#### add_rule
Saves a new rule.
- **Parameters:** `season`, `weather_field`, `comparison` (greater than or less than), `threshold` (number), `action` ("open" or "close")
- **Returns:** the saved rule: its new `id` plus all five fields

#### update_rule
Changes an existing rule.
- **Parameters:** `id`, plus whichever of the five fields are changing
- **Returns:** the updated rule with its `id`

#### delete_rule
Removes a rule. Marked destructive, so the host asks the user for approval before it runs.
- **Parameters:** `id`
- **Returns:** a confirmation that names the `id` it removed

### Resources
#### rules://all
The full list of saved rules.
- **Maps to:** `GET /api/rules`

#### rules://{id}
One rule, by its ID.
- **Maps to:** `GET /api/rules/{id}`

#### rules://season/{season}
Only the rules for one season, such as heating.
- **Maps to:** `GET /api/rules?season={season}`

Resources are read-only: the AI can look at the rules here but cannot change them. Only the tools change data.

### Prompts
#### create-rule
Walks the user through a new rule before `add_rule` runs. It asks, in order:
1. Season
2. Weather element (temperature, preceipitation or wind), with its units and allowed range shown
3. Comparison (greater than or less than)
4. Threshold value
5. Window state (open or close)

The create-rule prompt guides the AI on what a rule requires and what data is needed, so it asks the user for each value instead of guessing. That way the saved rule matches what the user intended.

#### window-checkin
Asks whether the user means day or night before `get_window_advice` runs, so the tool always receives a valid period.

**JSON-RPC.** Every call between the MCP client and this server is a JSON-RPC message that names the method (such as running a tool) and carries its parameters. The reply comes back in the same format, as either a result or an error.

**Resource URIs.** Resources follow one pattern, `rules://`, so the model can find the rules and request exactly the piece it needs: all rules, one rule by ID, or one season's rules.

**Transport.** The server uses streamable HTTP because n8n runs on a separate hosted server, so the connection has to work over the network. It also leaves room to expand access later. Because the MCP protocol is the same on every transport, stdio could still be used for local testing without rewriting the server.

### MCP Protocol Principles (JSON-RPC and Transport)

## c. Interaction Data Flow



### Decorator Implementation Details
### Dynamic Context and Error Handling

## d. Prompt Context and Parameter Extraction
### Resource Safety

## e. Technology Stack

## f. Implementation Steps
```

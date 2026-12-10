<!--
name: 'Data: Tool use reference — Ruby'
description: >-
  claude-api skill reference file (Tool use reference — Ruby) inlined as <doc>
  or extracted for the model to Read when the skill's Reading Guide points to
  it.
ccVersion: 2.1.340
-->
# Tool Use - Ruby

For conceptual overview (tool definitions, tool choice, tips), see [shared/tool-use-concepts.md](../../shared/tool-use-concepts.md).


## Tool Use

The Ruby SDK supports tool use via raw JSON schema definitions and also provides a beta tool runner for automatic tool execution.

### Tool Runner (Beta)

```ruby
class GetWeatherInput < Anthropic::BaseModel
  required :location, String, doc: "City and state, e.g. San Francisco, CA"
end

class GetWeather < Anthropic::BaseTool
  doc "Get the current weather for a location"

  input_schema GetWeatherInput

  def call(input)
    "The weather in #{input.location} is sunny and 72°F."
  end
end

client.beta.messages.tool_runner(
  model: :"{{OPUS_ID}}",
  max_tokens: 16000,
  tools: [GetWeather.new],
  messages: [{ role: "user", content: "What's the weather in San Francisco?" }]
).each_message do |message|
  puts message.content
end
```

### Denying a tool call in the runner

For human approval, use the manual loop below. If you use the runner, `each_message` yields each assistant message before its tools run. To deny a call, pass that message's role and content and a user message holding one `tool_result` per tool call to `runner.feed_messages` (separate arguments, not an array): the runner sends those and never calls the tool. `runner.params[:messages] = ...` does the same, but appending in place with `<<` doesn't, and the tool still runs. `max_iterations:` doesn't count a turn you answered with `feed_messages`, so bound those yourself.

```ruby
runner = client.beta.messages.tool_runner(
  model: :"{{OPUS_ID}}",
  max_tokens: 16000,
  max_iterations: 5,
  tools: [SendEmail.new],
  messages: [{ role: "user", content: "Email the report to the team" }]
)

denied_turns = 0
runner.each_message do |message|
  tool_uses = message.content.select { |block| block.type == :tool_use }
  next if tool_uses.empty? || user_approved?(tool_uses)
  break if (denied_turns += 1) > 5

  runner.feed_messages(
    { role: "assistant", content: message.content },
    { role: "user", content: tool_uses.map { |block|
      { type: "tool_result", tool_use_id: block.id, content: "user declined", is_error: true }
    } }
  )
end
```

### Manual Loop

See the [shared tool use concepts](../../shared/tool-use-concepts.md) for the tool definition format and agentic loop pattern.

---


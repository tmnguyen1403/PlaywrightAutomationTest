## Observing problem testing with mcp playwright
1. Connect to MCP Playwright server might take forever (server not start, server failed). How to timeout and indicate that cannot connect to the server.
2. Need to run with this to generate trace on failure
+ npx -y @playwright/mcp@latest --host 0.0.0.0 --port 8080 --output-dir "/var/tmp/playwrightoutput" --save-trace
+ To load the trace, launch playwright trace viewer npx playwright show-trace /var/tmp/playwrightoutput/traces-1756692337133.zip
+ Note that the trace folder is not zipped. So we have to zip it first before pass it in to playwright trace viewer
3. Since there is trace generate on failure, we need to setup storage to load the trace
4. There are possible of false positive or true negative when the agent response. We need to do prompt engineer and test further.
We also need to determine the LLM model that we want to test with. Probably GPT-5
5. we need to explore the https://github.com/microsoft/playwright-mcp
to understand its other capabilities
6. Dependencies
+ node > 24.0
+ npx - should already be installed with node

## Disclaimer
The project is a reference from https://github.com/microsoft/ai-agents-for-beginners.git

## Set up
1. python > 3.12
2. create python venv
3. Install requirement: python3 -m pip install -r requirements.txt
4. Test with notebook 11-mcpplaywright_improve.ipynb

## Test iteration
1. There is a big difference between using gpt-5-nano vs gpt-4.1-mini. I think we should start testing on gpt-5-nano

## Reference

1. Manual function invocation: https://learn.microsoft.com/en-us/semantic-kernel/concepts/ai-services/chat-completion/function-calling/function-invocation?pivots=programming-language-python
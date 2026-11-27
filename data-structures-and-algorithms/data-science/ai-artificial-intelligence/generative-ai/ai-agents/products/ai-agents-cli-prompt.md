# Agents CLI prompt

ai-agents-cli-prompt.md

*   claude

    ```shell
    claude -p "your prompt" 
    ```

*   copilot

    ```shell
    copilot -p "your prompt" 
    ```

*   codex

    ```shell
    codex "Refactor src/api.ts to use async/await and add error handling"
    ```

*   pi

    ```shell
    pi --print "Summarize the changes in this repository"
    ```
    
    ```shell
    pi --mode json "Review this repository" > events.jsonl
    ```

*   opencode

    ```shell
    opencode run "Explain this repository"
    ```
    
    ```shell
    opencode --server http://localhost:4096
    ```

*   hermes

    ```shell
    hermes chat -q "<prompt>"
    ```
    *   https://www.glukhov.org/ai-systems/hermes/hermes-agent-cli-cheatsheet/

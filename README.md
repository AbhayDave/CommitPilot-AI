# AI Commit Message Generator

A Python tool that automatically generates concise, meaningful Git commit messages from staged changes using the Ollama API (default model: Mistral, configurable).


## 🚀 Features
- Analyzes staged changes using `git diff`
- Generates commit messages that are specific and descriptive
- Allows you to accept or edit the suggested message
- Automates the commit process
- Provides detailed logging for transparency


## 📋 Prerequisites
Ensure the following are installed:
- Python 3.6+
- Git (installed and configured)
- Ollama installed and running
- Python packages: `requests` `loguru`

## ⚙️ Installation

1. Clone the repository

    ```
    git clone https://github.com/AbhayDave/CommitPilot-AI.git

    cd CommitPilot-AI
    ```
2. Install dependencies
    ```
    pip install -r requirements.txt
    ```

3. Start Ollama
   ```
   ollama serve
   ```

## 🧑‍💻 Usage

1. Stage your changes
    ```
    git add .
    ```

2. Run the script:
    ```
    bash com_pilot
    ```

    com_pilot is a bash script that retrieves staged diffs and uses the Mistral model to suggest commit messages.

3. Review the suggested message:
    - Press Enter to accept
    - Or type a custom message and press Enter

4. The script commits your changes and displays feedback.

## ⚙️ How It Works

1. Retrieves the staged diff using Git

2. Sends the diff to the Ollama API with a commit-message prompt

3. Receives and processes the generated message

4. Prompts the user for approval or modification

5. Executes git commit with the final message
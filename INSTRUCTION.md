# Getting Started with awesome-rag-prompts

A complete beginner's guide to downloading, browsing, and using this repository - no programming experience assumed.

> **A quick note before you start:** this repository is a *collection of text files* (prompt templates for building RAG - Retrieval-Augmented Generation - systems). It is **not a program you install or run**. There's nothing to launch, no server to start, and no dependencies to install. You just need a way to open and read Markdown (`.md`) files, and a way to copy text out of them into whatever AI tool or codebase you're building. This guide covers exactly that.

---

## Table of Contents

1. [What's actually in this repo](#whats-actually-in-this-repo)
2. [Getting the files onto your computer](#getting-the-files-onto-your-computer)
3. [Reading Markdown files (three easy options)](#reading-markdown-files-three-easy-options)
4. [Finding the prompt you need](#finding-the-prompt-you-need)
5. [Using a prompt](#using-a-prompt)
6. [Optional: installing a code editor for a nicer view](#optional-installing-a-code-editor-for-a-nicer-view)
7. [Optional: installing Git (for future updates)](#optional-installing-git-for-future-updates)
8. [Troubleshooting](#troubleshooting)
9. [FAQ](#faq)
10. [Common mistakes](#common-mistakes)
11. [Security recommendations](#security-recommendations)
12. [Next learning steps](#next-learning-steps)

---

## What's actually in this repo

- `README.md` - the main overview: what RAG is, and an index of everything else.
- 15 folders (`legal/`, `medical/`, `financial/`, `code/`, etc.) - each contains one `.md` file with prompt templates tuned for that type of document.
- Every prompt file follows the same shape: **Use Case**, **Recommended Retrieval Setup**, **System Prompt**, **User Prompt Template**, and **Notes**.

There is no software here - just well-organized text you'll copy into *your own* AI application, chatbot, or script.

---

## Getting the files onto your computer

You have two options, ranked easiest first.

### Option A - Download as a ZIP (easiest, no accounts needed)

1. Go to the repository's GitHub page in your web browser.
2. Click the green **Code** button.
3. Click **Download ZIP**.
4. Find the downloaded `.zip` file (usually in your `Downloads` folder) and double-click it to extract it - on Windows this happens automatically or via right-click -> *Extract All*; on Mac, just double-click the file.
5. You now have a regular folder of files you can open like any other folder.

### Option B - Clone it with Git (better if you want future updates)

See [Installing Git](#optional-installing-git-for-future-updates) below if you want this route instead.

---

## Reading Markdown files (three easy options)

Markdown (`.md`) files are just plain text with light formatting symbols (like `#` for headings and `**bold**` for bold). You can read them several ways:

1. **On GitHub itself (simplest):** if you're browsing the repository on github.com, GitHub automatically renders every `.md` file as nicely formatted text - just click the file name. No download needed at all if you're only reading, not copying into a project.
2. **In any text editor:** double-click a `.md` file and open it with Notepad (Windows), TextEdit (Mac), or any text editor. You'll see the raw formatting symbols, which is a little less pretty but completely readable.
3. **In a code editor with Markdown preview (nicest):** see [the optional VS Code section](#optional-installing-a-code-editor-for-a-nicer-view) below - this renders the formatting like GitHub does, locally.

---

## Finding the prompt you need

1. Open `README.md` first - its Table of Contents and "Repository Structure" section map out everything.
2. Match your document type to a folder: reviewing a contract -> `contracts/`; summarizing a research paper -> `research/`; building a customer support bot -> `knowledge-base/`; and so on.
3. If your use case doesn't map cleanly to a specific domain, start with `prompt-patterns/patterns.md` - it has general-purpose, reusable templates.

---

## Using a prompt

Each prompt file gives you two things to copy:

- A **System Prompt** - the instructions that set the AI's role and rules.
- A **User Prompt Template** - the message format with placeholders (written like `{{this}}`) for your actual question and retrieved content.

To use one:

1. Open the relevant `.md` file.
2. Copy the **System Prompt** block into your AI tool's system/instructions field (in an API call, a chatbot's custom-instructions setting, etc.).
3. Copy the **User Prompt Template**, and replace every `{{placeholder}}` with your real data - your retrieved document chunks, your user's question, and so on.
4. Read the **Notes** section at the bottom of the file - it usually flags domain-specific pitfalls worth knowing before you rely on the prompt.

You don't need to run any code to do this - it's a copy-paste-and-adapt workflow into whatever system you're already building or using.

---

## Optional: installing a code editor for a nicer view

If you'll be browsing these files a lot, Visual Studio Code gives you a much nicer reading experience (formatted preview, search-across-files, etc.) than a plain text editor.

1. Go to `https://code.visualstudio.com`.
2. Click the **Download** button for your operating system (Windows or Mac).
3. Run the installer and accept the defaults.
4. Open VS Code, then **File -> Open Folder...**, and select the `awesome-rag-prompts` folder you extracted earlier.
5. Click any `.md` file, then click the small preview icon in the top-right corner of the editor (or right-click the file tab -> **Open Preview**) to see it rendered like GitHub does.

**Recommended extension:** search the Extensions panel (the four-squares icon on the left) for "Markdown All in One" and click **Install** - it improves the preview and adds handy Markdown shortcuts. Not required, just convenient.

---

## Optional: installing Git (for future updates)

Git lets you re-download just the *changes* to this repo later, instead of a fresh ZIP every time. Skip this section entirely if you're happy re-downloading the ZIP occasionally.

1. Go to `https://git-scm.com/downloads`.
2. Download the installer for your OS and run it, accepting the defaults.
3. **Windows:** open the Start Menu, search for "Git Bash," and open it - this gives you a terminal with Git ready to use.
   **Mac:** open **Terminal** (search for it with Spotlight, `Cmd + Space`, then type "Terminal").
4. Navigate to the folder where you want the repo to live, e.g.:
   ```
   cd Documents
   ```
5. Clone the repository (replace the URL with the actual repo URL):
   ```
   git clone https://github.com/USERNAME/awesome-rag-prompts.git
   ```
6. To pull future updates, navigate into the folder and run:
   ```
   git pull
   ```

---

## Troubleshooting

- **"I double-clicked a `.md` file and it opened as a giant wall of symbols."** That's expected in a plain text editor - the `#`, `*`, and `-` characters are formatting markup, not typos. Use GitHub's web view or VS Code's preview mode for a rendered version.
- **"The ZIP download didn't extract automatically."** Right-click the `.zip` file and choose *Extract All* (Windows) or *Open With -> Archive Utility* (Mac).
- **"I can't find the file I need."** Start from `README.md`'s Table of Contents - every domain folder is listed there with a short description.
- **"`git clone` says command not found."** Git isn't installed yet, or your terminal needs to be restarted after installing it - close and reopen the terminal window and try again.

---

## FAQ

**Do I need to know how to code to use this repo?**
No. Reading and copying the prompt text requires no programming. You'll only need code if you're building your own RAG application to *use* these prompts in - and that code lives in your own project, not this repo.

**Do I need Python, Node, or any runtime installed?**
No - nothing in this repository executes. It's reference material.

**Is there anything to "run" or "start"?**
No. There's no `Start App.bat` or equivalent in this repo, because there's no application - just text files.

**Can I use these prompts with any AI model, or only Claude?**
The prompts are model-agnostic - they're general prompt-engineering text, not tied to a specific API or vendor.

**Is this safe to use commercially?**
The README states an MIT license, though as noted in `PROJECT_REVIEW.md`, an actual `LICENSE` file is currently missing from the repo - worth checking for before relying on the license claim.

---

## Common mistakes

- Trying to "run" the repo like a program - there's nothing to execute.
- Copying only the User Prompt Template and skipping the System Prompt - most of these templates are designed as a *pair*; using only one weakens the grounding/citation behavior the prompt is designed for.
- Forgetting to replace every `{{placeholder}}` before sending a prompt to an AI model - a literal `{{user_question}}` left in the text will confuse most models.
- Skipping the **Notes** section - it's short, but it's where domain-specific gotchas (e.g., legal citation handling, medical disclaimers) live.

---

## Security recommendations

- These prompt files contain no secrets, API keys, or credentials - nothing to protect within the repo itself.
- When you *use* these prompts in your own RAG application, keep any API keys for your embedding/LLM provider out of files you commit to version control - use a local `.env` file (excluded via `.gitignore`) in *your* project, not in this one.
- Several prompts (legal, medical, financial) are written to include disclaimers ("this is not legal/medical/financial advice") - keep those disclaimers intact if you deploy the prompts in a user-facing product.

---

## Next learning steps

- If you're new to RAG concepts generally, read the README's "What is RAG" through "Metadata" sections in order - they build on each other.
- If you're ready to build something, start with `prompt-patterns/patterns.md` for general templates, and pick one domain folder that matches a real project you have in mind.
- If you want to eventually contribute new prompt files back to this repo, see the section-format described in the README's "How to Use These Prompts," and try to match the existing five-section structure other files use.

This project uses https://docs.grok.com/build/agents-window/api/origin.
The Grok Origin API is likely newer than your training data—do not guess at API details from memory.
Always fetch the LLM-friendly index https://docs.grok.com/build/agents-window/api/origin/llms.txt or the complete reference https://docs.grok.com/build/agents-window/api/origin/llms-full.txt before making any claims about endpoints, request/response shapes, or authentication requirements.

Import classes at the top of the file rather than using fully-qualified names inline.

`~/.m2/settings.xml` should activate the `may-spotless-apply` profile by default,
so every `mvn test` / `mvn hpi:run` automatically runs Spotless formatting (including removing unused imports).

When committing changes to Git after multiple user interactions, ensure that the commit message reflects the actual code changes since the last commit.
The message should not mention changes that were attempted but then reverted or amended in the working copy.

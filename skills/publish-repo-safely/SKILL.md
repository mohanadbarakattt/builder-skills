---
name: publish-repo-safely
description: Use before making a private project public or pushing it to a new public repo. Finds secrets, personal data and missing licence files, including in old commits.
---

# Publish a repo safely

Public code is copied within minutes, so check first and push last.

1. Work on a copy. Leave the private original as it is.
2. Search the current files for API keys, tokens, passwords, .env files, email addresses, phone numbers, home folder paths and client names.
3. Search the history too: `git log -p --all` shows deleted secrets. If one was ever committed, start the public copy with a fresh history and tell the owner to replace that key.
4. Swap personal config for an example file that a stranger can fill in.
5. Turn off anything that watches, records or sends data by default. Say in the README what the app reads and where it goes.
6. Add a LICENSE. Public code without one is not open source.
7. Follow the README on a clean clone and run the tests.
8. Show the owner the file list and what you removed. Push only after they say yes.

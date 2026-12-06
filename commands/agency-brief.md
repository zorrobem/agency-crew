---
description: Create or update the client brief (.agency/brief.md) the whole crew reads.
---
Create `.agency/brief.md` from this plugin's `templates/brief.md` if it does not exist (the template is at `${CLAUDE_PLUGIN_ROOT}/templates/brief.md`). Then interview the user one short group of questions at a time to fill it in, starting with the most important empty fields. Save after each answer. $ARGUMENTS

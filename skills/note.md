Save a note to the notes app (running at http://100.78.103.79:3002).

The arguments are: $ARGUMENTS

Steps:
1. If arguments were provided, use them as the note title. Otherwise, infer a short, descriptive title from the context of the current conversation.
2. Write the note body from the current conversation context — summarize the key content, decisions, or information worth saving. Format it in markdown with headers and bullet points as appropriate.
3. POST to http://100.78.103.79:3002/api/notes with JSON body `{"title": "...", "body": "..."}` using the Bash tool and curl.
4. Confirm success with the note title and id from the response. If it fails, report the error.

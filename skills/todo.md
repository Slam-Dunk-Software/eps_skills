Add a todo item to the todo app (running at http://100.78.103.79:8765).

The arguments are: $ARGUMENTS

Steps:
1. If arguments were provided, use them as the todo text. Otherwise, infer a short, actionable todo from the context of the current conversation.
2. POST to http://100.78.103.79:8765/tasks with JSON body `{"text": "..."}` using the Bash tool and curl.
3. Confirm success with the todo text and id from the response. If it fails, report the error.

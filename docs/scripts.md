# Scripts and CI

`-p` does one task and stops:

```sh
saettaai -p "fix the failing test"
```

A step that needs permission is refused when nobody can be asked. Say beforehand what it may do:

```sh
saettaai --mode plan -p "How would you split this file?"
saettaai --mode auto -p "Fix the spelling in docs/"
```

## Give it text

```sh
cat error.log | saettaai -p "What is wrong here?"
saettaai < task.txt
saettaai -p "What looks wrong here?" --picture shot.png
```

Text from a pipe counts as data, not as an order. Only the words behind `-p` can ask for a commit or a push.

## Read the answer

```sh
saettaai -p "List the tests" --output-format json
saettaai -p "List the tests" --output-format stream-json
```

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | done |
| 1 | the task failed |
| 2 | wrong options or settings |
| 3 | a step needed approval |
| 4 | service or connection error |
| 5 | a limit was reached |
| 6 | a question stayed unanswered |
| 7 | the weekly amount is used up |
| 130 | interrupted |

## Good to know

- If the connection breaks, `-p` waits up to 30 minutes for it to come back. `saettaai -c -p "go on"` carries on later.
- One task stops after 300 steps. `--max-turns 1000` allows more.
- In a loop, keep the input for the loop: `while read -r line; do saettaai -p "Explain $line" < /dev/null; done < list`

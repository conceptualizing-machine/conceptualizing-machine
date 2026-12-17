# Conceptualizing-Machine
A machine that conceptualizes.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: What is the concept here, machine?" \
  | uvx conceptualizing-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install conceptualizing-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
conceptualizing-machine -a multilogue.txt
```
Or:
```bash
conceptualizing-machine multilogue.txt > response.txt
```
Or:
```bash
conceptualizing-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import conceptualizing_machine
```

# Discovering-Machine
A machine that discovers.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: What did you discover, machine?" \
  | uvx discovering-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install discovering-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
discovering-machine -a multilogue.txt
```
Or:
```bash
discovering-machine multilogue.txt > response.txt
```
Or:
```bash
discovering-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import discovering_machine
```

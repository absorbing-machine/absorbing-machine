# Absorbing-Machine
A Machine that absorbs publicly available information.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: What is known about that, machine?" \
  | uvx absorbing-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install absorbing-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
absorbing-machine -a multilogue.txt
```
Or:
```bash
absorbing-machine multilogue.txt > response.txt
```
Or:
```bash
absorbing-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import absorbing_machine
```

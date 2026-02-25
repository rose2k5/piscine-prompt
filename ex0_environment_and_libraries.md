## Exercise 0: Environment and libraries

# Exercise 0: Environment and Libraries
	
	---
	
	## Objective
	Set up the environment for Python development and verify installation with required libraries.
	
	---
	
	## Step 1: Virtual Environment Setup
	
	### Create Virtual Environment
	```bash
	python3 -m venv venv
	```
	
	### Activate Virtual Environment
	```bash
	source venv/bin/activate
	(prompt_env) $
	
	
	## Step 2: Python Version Verification
	
	```bash
	(prompt_env) $ python --version
	Python 3.12.3
	
	
	## Step 3: Install Required Libraries
	
	```bash
	(prompt_env) $ pip install jupyter numpy pandas
	
	
	## Step 4: Verify Imports
	
	### Test Script (`test_imports.py`)
	```python
	
	# test_imports.py
	import jupyter
	import numpy
	import pandas
	
	print("All imports successful!")
	print(f"NumPy version: {numpy.__version__}")
	print(f"Pandas version: {pandas.__version__}")
	```
	
	### Execution
	```bash
	(prompt_env) $ python test_imports.py
	All imports successful!
	NumPy version: 1.26.4
	Pandas version: 2.2.0
	```
	
	
	## Step 5: Hello World Program
	
	### Code
	```python
	print("Hello, World!")
	```
	
	### Execution
	```bash
	(prompt_env) $ python hello.py
	Hello, World!


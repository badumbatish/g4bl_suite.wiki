Ever wish you were able to tell your computer to parallel process different configurations of parameters of your G4Beamline file by just telling them: "Here are:"
* The full path of your g4bl command
* The g4bl file you want it to run
* A python dictionary that comprises of the parameters and lists of their possible values.
* [Optional] The number of process you want your computer to spawn.
* [Optional] How many tasks you want assigned to each process.

Well, here comes 
```python
def automate(cmd: str, param_dict: dict, file_name : str,process_count = 1, chunksize = 1)
```

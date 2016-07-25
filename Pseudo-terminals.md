Pseudo-terminals can be used to automate testing Arunos.

To create a pseudo-terminal in python:
```python
master, slave = os.openpty()
print os.ttyname(slave)
```

Then, pass ```-serial slave_name``` as an argument to ```qemu-system-arm```.

In python, we read and write to the master. We can do this using ```os.read()``` and ```os.write()```. To check if there is data in master to read, we can use:
```python
fmr = os.openfd(master, "r")
if select.select([fmr],[],[], 0)[0]:
  ...
```

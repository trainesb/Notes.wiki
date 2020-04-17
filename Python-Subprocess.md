# Passing Command Line Arguments
```
import subprocess
p = subprocess.Popen(["date"], stdout=subprocess.PIPE, shell=True)
(out, err) = p.communicate()
print("Today is ", out)
```

# Get Real Time Output
```
import subprocess
cmd = "ping -c4 www.google.com"
p = subprocess.Popen(cmd, shell=True, stderr=subprocess.PIPE)
while True:
  out = p.stderr.read(1)
  if out == '' and p.poll() != None:
    break
  if out != '':
    sys.stdout.write(out)
    sys.stdout.flush()
```

# ```subprocess.check_output()```
Returns the output of the command as a string

# ```shell=True```
The command string is interpreted as a raw shell command

# To Run Command and Force Exception
```
subprocess.run([""], check=True)
```

# Store Output And Error Message In A String
```
import subprocess
cp = subprocess.run(["ls", "-lha"], universal_newlines=True, stdout=subprocess.PIPE, stderr=subprocess.PIPE)
print(cp.stdout)
print(cp.stderr)
print(cp.returncode)
```

If ```cp.returncode``` is ```0``` then ```stderr``` will be an empty string (no error occurred), else ```stdout``` will be the empty string (error occurred).

# Multiple Commands (PIPE Commands Together)
```
from subprocess import Popen, PIPE
p1 = Popen(["ls", "-lha"], stdout=PIPE)
p2 = Popen(["grep", "foo bar"], stdin=p1.stdout, stdout=PIPE)
p1.stdout.close()
out = p2.communicate()[0]
print("Out: ", out)
```
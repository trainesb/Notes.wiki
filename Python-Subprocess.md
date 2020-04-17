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


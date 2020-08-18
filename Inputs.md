## Pull Up / Pull Down
1. `GPIO.setup(channel, GPIO.IN, pull_up_down=GPIO.PUD_UP)`: sets the input channel to 3.3v
1. `GPIO.setup(channel, GPIO.IN, pull_up_down=GPIO.PUD_DOWN)`: sets the input channel to 0v

## Edge Detection & Interrupts
1. **wait_for_edge() Function** - Blocks execution of the program until an edge is detected
a. You can detect edges of type `GPIO.RISING`, `GPIO.FALLING`, or 'GPIO.BOTH`: `GPIO.wait_for_edge(channel, edge)`
b. Specify timeout with: 
```
channel = GPIO.wait_for_edge(channel, edge, timeout=5000)
if channel is None:
    print('Timeout occurred')
else:
    print('Edge detected on channel: ', channel)
```

2. **event_detected() Function** - Used in a loop that won't miss change in state while CPU is busy working
_* Can detect events for `GPIO.RISING`, `GPIO.FALLING`, or 'GPIO.BOTH`_
```
GPIO.add_event_detect(channel, GPIO.RISING)        # add rising edge detection on a channel
do_something()
if GPIO.event_detected(channel):
    print('Button pressed')
```
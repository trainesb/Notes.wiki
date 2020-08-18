## Pull Up / Pull Down
1. `GPIO.setup(channel, GPIO.IN, pull_up_down=GPIO.PUD_UP)`: sets the input channel to 3.3v
1. `GPIO.setup(channel, GPIO.IN, pull_up_down=GPIO.PUD_DOWN)`: sets the input channel to 0v

## Edge Detection & Interrupts
**1. wait_for_edge() Function** - Blocks execution of the program until an edge is detected
a. You can detect edges of type `GPIO.RISING`, `GPIO.FALLING`, or `GPIO.BOTH`: `GPIO.wait_for_edge(channel, edge)`
b. Specify timeout with: 
```
channel = GPIO.wait_for_edge(channel, edge, timeout=5000)
if channel is None:
    print('Timeout occurred')
else:
    print('Edge detected on channel: ', channel)
```

**2. event_detected() Function** - Used in a loop that won't miss change in state while CPU is busy working
_* Can detect events for `GPIO.RISING`, `GPIO.FALLING`, or `GPIO.BOTH`_
```
GPIO.add_event_detect(channel, GPIO.RISING)        # add rising edge detection on a channel
do_something()
if GPIO.event_detected(channel):
    print('Button pressed')
```

**3. Threaded Callbacks** 
- RPi.GPIO runs a 2nd thread for callback functions, so they can run at the same time as your main program
```
def my_callback(channel):
    print('This is a edge event callback function!')
    print('Edge detected on channel %s'%channel)
    print('This is ran in a different thread, then your main program')

GPIO.add_event_detect(channel, GPIO.RISING, callback=my_callback)
```
- Using more then one callback function (_*Multiple functions are ran sequentially, in the order they have been defined_)
```
def my_callback_one(channel):
    print('Callback One')

def my_callback_two(channel):
    print('Callback Two')

GPIO.add_event_detect(channel, GPIO.RISING)
GPIO.add_event_callback(channel, my_callback_one)
GPIO.add_event_callback(channel, my_callback_two)
```

**4. Switch Debounce**
- Callbacks may be called more then once due to _switch bounce_. To fix _switch bounce_ you can:
a. Add a 0.1uF capacitor across the switch
b. Software debouncing: 
```GPIO.add_event_detect(channel, GPIO.RISING, callback=my_callback, bouncetime=200)``` 
or,
 ```GPIO.add_event_callback(channel, my_callback, bouncetime=200)```
c. A combination of both

**5. Remove Event Detection** - `GPIO.remove_event_detect(channel)`
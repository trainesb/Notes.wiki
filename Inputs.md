## Pull Up / Pull Down
1. `GPIO.setup(channel, GPIO.IN, pull_up_down=GPIO.PUD_UP)`: sets the input channel to 3.3v
1. `GPIO.setup(channel, GPIO.IN, pull_up_down=GPIO.PUD_DOWN)`: sets the input channel to 0v

## Edge Detection & Interrupts
### 1. wait_for_edge() Function
- Blocks execution of the program until an edge is detected
# Module Basics

## Import
`import RPi.GPIO as GPIO`

## IO Pin Numbering
1. Pin numbers on the P1 header (Most reliable, regardless of board revision): `GPIO.setmode(GPIO.BOARD)`
2. Broadcom SOC (BCM) Numbering: `GPIO.setmode(GPIO.BCM)`
_* Check what numbering system is being used with: `mode = GPIO.getmode()`_

## Warnings
Toggle warnings off with: `GPIO.setwarnings(False)`

## Setup A Channel
_* Channel is the IO pin numbering; BOARD or BCM_
1. To set channel as input: `GPIO.setup(channel, GPIO.IN)`
2. To set channel as output: `GPIO.setup(channel, GPIO.OUT)`
    a. Set an initial value for an output channel: `GPIO.setup(channel, GPIO.OUT, initial=GPIO.HIGH)`

### Setup Multiple Channels
```
chan_list = [11, 12]    # add as many channels as you want!
                        # you can use tuples instead i.e.:
                        # chan_list = (11, 12)
GPIO.setup(chan_list, GPIO.OUT)
```

## Read Input Value: `GPIO.input(channel)`
- Return will either be `0`/`GPIO.LOW`/`False` or `1`/`GPIO,HIGH`/`True`

## Set Output State: `GPIO.output(channel, state)`
` State can be `0`/`GPIO.LOW`/`False` or `1`/`GPIO.HIGH`/`True`

### Set Output State For Multiple Channels
```
chan_list = [11, 12]                                 # also works with tuples
GPIO.output(chan_list, GPIO.LOW)                     # sets all to GPIO.LOW
GPIO.output(chan_list, (GPIO.HIGH, GPIO.LOW))        # sets first HIGH and second LOW
```

## Cleanup
1. Clean up all channels: `GPIO.cleanup()`
2. Clean up specific channels: `GPIO.cleanup( [channel1, channel2] )`

## Get Raspberry Pi Info
1. Information about RPi: `GPIO.RPI_INFO`
2. Get the Raspberry Pi board version: `GPIO.RPI_INFO['P1_REVISION']`
3. Get the RPi.GPIO version: `GPIO.VERSION`
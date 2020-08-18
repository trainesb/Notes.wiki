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
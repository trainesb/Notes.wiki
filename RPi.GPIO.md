# Module Basics

## Import
`import RPi.GPIO as GPIO`

## IO Pin Numbering
1. Pin numbers on the P1 header (Most reliable, regardless of board revision): `GPIO.setmode(GPIO.BOARD)`
2. Broadcom SOC (BCM) Numbering: `GPIO.setmode(GPIO.BCM)`
* Check what numbering system is being used with: `mode = GPIO.getmode()`

## Warnings
Toggle warnings off with: `GPIO.setwarnings(False)`

## Setup A Channel
_* Channel is the io pin numbering; BOARD or BCM_
1. To set channel as input: `GPIO.setup(channel, GPIO.IN)`
2. To set channel as output: `GPIO.setup(channel, GPIO.OUT)`
    a. Set an initial value for an output channel: `GPIO.setup(channel, GPIO.OUT, initial=GPIO.HIGH)`
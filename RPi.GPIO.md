# Module Basics

## Import
`import RPi.GPIO as GPIO`

## IO Pin Numbering
1. Pin numbers on the P1 header (Most reliable, regardless of board revision)
`GPIO.setmode(GPIO.BOARD)`
2. Broadcom SOC (BCM) Numbering
`GPIO.setmode(GPIO.BCM)`
* Check what numbering system is being used with: `mode = GPIO.getmode()`
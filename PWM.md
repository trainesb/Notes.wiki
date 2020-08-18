## Create PWM Instance - `p = GPIO.PWM(channel, frequency)`

## Start PWM - `p.start(dc)    # dc is the duty cycle (0.0 <= dc <= 100.0)`

## Change Frequency - `p.ChangeFrequency(freq)    # freq is the new frequency in Hz`

## Change The Duty Cycle - `p.ChangeDutyCycle(dc)    # 0.0 <= dc <= 100`

## Stop PWM - `p.stop()`
- _* PWM will also stop if the variable `p` goes out of scope_
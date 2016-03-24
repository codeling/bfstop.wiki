## Adaptive Delay

This feature is intended to be a measure against distributed attacks, it is accessible through the "Delay" configuration page.

If enabled, then the more failed logins there are per hour, the longer the delay that's used before a failed login response is shown.
Every failed login response message is per default delayed for the standard "delay" time.
As soon as the attacks per hour go over the "min. threshold", the adaptive threshold linearly increases, and reaches the maximum of "Maximum delay" seconds when "max. threshold" is reached.

When "adaptive delay" is set to disabled, all settings below don't have any effect, only the "delay" is also used by itself for delaying the response each failed login attempt.

This adaptive delay procedure is also described in the mouse-over-hint for "Adaptive delay".
A short discussion of each parameter is given in the mouse-over hints.

The unit of all delays ("delay", max. delay") is seconds.

The unit of "min. threshold" and "max. threshold" is attacks per hour.

For upcoming versions there are plans to improve the defence against distributed attachs through adaptive failed login allowances (which are probably more effective than delaying response), see here: #76
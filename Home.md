# Protocol desiderata

Default port: 9162

## On connection

```
client <-- server
/welcome n
```

where `n` is an integer client id unique to the current server process.

## bang

```
client --> server
/wantbang
```

The client will then periodically receive

```
client <-- server
/bang n
```

where `n` is the value of the current tick when the message was composed. This will not take account of network transmission time. 

## eval

```
client --> server
/eval x
```

where `x` is a Tidal pattern. This may include carriage returns, for example:

```
/eval sound "bd sn"
  # vowel "{a e i o u}%1"
```

On successful evaluation:

```
client <-- server
/eval ok t x
```

where `t` is the time (seconds since epoch in decimal) of evaluation and `x` is the pattern that was evaluated.

On unsuccessful evaluation:

```
client <-- server
/eval nok t x
```

where `t` is the time of failure and `x` is the error message from the compiler. (note that due to current
internal limitations, there may be a slight delay before further `/eval` messages will be processed, in the meantime they will be queued).

There are experimental commands concerning tempo:

* `/faster` speeds up the tempo, currently by `0.01` cycles per second.
* `/slower` slows down the tempo, currently by `0.01` cycles per second.
* `/nudge t` bumps the clock forward (or if negative number is given,
  backwards) by `t` seconds, in effect changing the phase of the
  cycle.

Please share reports of success / failure with Alex (yaxu) on the
TOPLAP slack (https://toplap.org/toplap-on-slack/) or via email:
alex@slab.org

Patches welcome.

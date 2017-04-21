# tidal-websocket RFC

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
/bang n cps
```

where `n` is the value of the current tick when the message was composed and `cps` is the current cycles per second value. This will not take account of network transmission time. 

## typecheck

```
client --> server
/typecheck x
```

where `x` is a Tidal pattern. This may include carriage returns, for example:

```
/typecheck sound "bd sn"
  # vowel "{a e i o u}%1"
```

On successful type check:

```
client <-- server
/typecheck ok x
```

where `x` is the pattern that was evaluated.

On unsuccessful type check:

```
client <-- server
/typecheck nok x
```

where `x` is the error message from the compiler. (note that due to current
internal limitations, there may be a slight delay before further `/typecheck` messages will be processed, in the meantime they will be queued).

## play

`/play` works the same as `/typecheck`, except the pattern is run by the server, i.e.:

```
client --> server
/play x
```

```
client <-- server
/play ok t x
```
where `t` is the time (seconds since epoch in decimal) of evaluation and `x` is the pattern that is now playing.

```
client <-- server
/play t nok x
```

where `t` is the time of failure and `x` is the error message from the compiler. (note that due to current
internal limitations, on error there may be a slight delay before further `/play` messages will be processed, in the meantime they will be queued).

Each client has a distinct tidal process running on the server. Sending a new pattern will replace the currently running one (but only if the pattern evaluates successfully). To have distinct patterns running concurrently, either use e.g. the tidal `stack` command, or open a separate connection.

## eval

`/eval` works the same as `/typecheck`, except the pattern is evaluated and the events in the pattern returned as JSON. e.g.:

```
client --> server
/eval start end x
```

... where `start` and `end` is the timespan (in cycles) to evaluate, inclusive. E.g., to evaluate the first four cycles:

```
client --> server
/eval 0 3 x
```

On success:

```
client <-- server
/eval ok x
```

Where `x` are the events in JSON format. (example to follow..)

On error:

```
client <-- server
/play nok x
```
Where `x` is the error from the compiler.

## record

`/record` works the same as typecheck, but renders the given pattern as audio and returns a relative path to the recorded file.

```
client --> server
/record t x
```

where `t` is a number of cycles to record, and `x` is a Tidal pattern. This may include carriage returns, for example:

```
/record sound "bd sn"
  # vowel "{a e i o u}%1"
```

On success:

```
client <-- server
/record ok p
```

where `p` is a path to the recording.

On unsuccess:

```
client <-- server
/record nok x
```

where `x` is the error message from the compiler.

## Tempo

Experimental commands concerning tempo, intended for use with `play`.

### cps

```
client --> server
/cps cps
```

Sets the tempo to cycles per second given by `cps`.

```
client <-- server
/cps ok cps
```

where `cps` is the new cycles per second.

### faster

```
client --> server
/faster cps
```

Speeds up the tempo by the delta given by `cps`.

```
client <-- server
/faster ok cps
```

where `cps` is the new cycles per second.

### slower

```
client --> server
/slower cps
```

Slows down the tempo by the delta given by `cps`.

```
client <-- server
/slower ok cps
```

where `cps` is the new cycles per second.

### nudge

```
client --> server
/nudge t
```

`/nudge t` bumps the clock forward (or if negative number is given, backwards) by `t` seconds, in effect changing the phase of the cycle.

```
client <-- server
/nudge ok
```

## panic

```
client --> server
/panic
```

`/panic` silences the pattern.

```
client <-- server
/panic ok
```

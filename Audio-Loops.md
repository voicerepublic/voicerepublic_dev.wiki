In audio the sources of silence are always hard to distinguish. Hence whereever possible we try to detect silence an replace it with easily distinguishable audio loops.

## Loop 1

### Context

Streamboxx

### Reason

The Streamboxx has an audio device connected but Liquidsoap (the streaming process) has detected, that it receives only silence. Instead of streaming silence to the Streaming Server the silence is replaced by Loop 1. 

### Verification

On TTY3 on the Streamboxx you can see alternating messages of "Prepared" and "Finished loop1.wav".

### Fixes

1. Provide the Streamboxx with an audio signal other than silence.
2. Log in to the Streamboxx and restart the streaming process with `sudo killall liquidsoap`

## Loop 2

Context: Icebox (Streaming Server), Liquidsoap (Live Transcoding)

## Loop 3

Context: Icebox (Streaming Server), Liquidsoap (Live Transcoding)

## Peaceful Loop

Context: Icebox (Streaming Server), Icecast

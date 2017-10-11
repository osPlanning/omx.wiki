Cube 6.4.3 reads and writes OMX format.  The commands are:

```
; Example call: "C:\Program Files\Citilabs\CubeVoyager\VOYAGER.EXE" convert_to_omx.s /start

; OMX to TPP
CONVERTMAT FROM="C:\example.omx" TO="C:\example.mat" FORMAT=TPP COMPRESSION=7

; TPP to OMX
CONVERTMAT FROM="C:\example.mat" TO="C:\example_fromcube.omx" FORMAT=OMX COMPRESSION=7
```
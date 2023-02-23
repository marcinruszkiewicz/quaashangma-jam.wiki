# Resources:

## Prepare music

HL by default doesn't work with mp3s. Javascript by default doesn't work with ogg files.

Convert mp3 to ogg:

`ffmpeg -i heartbeat.mp3 -c:a libvorbis -q:a 4 heartbeat.ogg`

## Generating pak files

```
haxe -hl hxd.fmt.pak.Build.hl -lib heaps -main hxd.fmt.pak.Build
hl hxd.fmt.pak.Build.hl
```
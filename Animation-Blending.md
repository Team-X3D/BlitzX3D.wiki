```
Graphics3D 800, 600, 32, 2
SetBuffer BackBuffer()

model = LoadAnimMesh("walk_run.b3d")
PositionEntity model, 0, 0, 0

walkSeq = 0
runSeq = 1

While Not KeyHit(1)
	speed# = 0
	If KeyDown(200) Then speed# = 1

	BlendAnim model, walkSeq, 1 - speed#, 2, 1, 2
	BlendAnim model, runSeq, speed#, 2, 1, 2

	UpdateWorld
	RenderWorld
	Flip
Wend

End
```

### BlendAnim

```
BlendAnim(object, seq, weight#, mode, speed#, fade#)
```

Blends animation sequence `seq` on `object` toward `weight#`. `mode` is the usual loop mode (0 disable, 1 once, 2 loop, 3 pingpong), `speed#` is playback speed.

`fade#` is a ramp rate in weight units per second, not a duration. Time to reach target is roughly `|weight# - current| / fade#` seconds. 0 or less snaps instantly instead of ramping. The same `fade#` also controls the ramp down when stopped with `StopAnimBlend`

Only one blend exists per `seq` on an object, calling this again with the same `seq` updates it instead of creating another

Returns an internal slot index, or -1 on failure. Don't hang onto this value, indices shift as blends finish. Use `seq` to refer back to a blend, `StopAnimBlend` and `AnimBlendWeight` both take `seq`

### StopAnimBlend

```
StopAnimBlend(object, seq)
```

Ramps the blend for `seq` down to 0 using its own `fade#`, or stops instantly if `fade#` was 0 or less

### AnimBlendWeight

```
AnimBlendWeight#(object, seq)
```

Returns the current weight of the blend for `seq`, or 0 if none

### CountAnimBlends

```
CountAnimBlends(object)
```

Returns how many blends are active on `object`

Blends on the same object combine by weighted averaging, there's no cross-fade step between two sequences, each one just ramps its own weight
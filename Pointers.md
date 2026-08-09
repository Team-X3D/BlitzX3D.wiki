## AddressOf

```
address% = AddressOf ( var )
```

Returns the memory address of `var` as an `Int`. Works on Locals, Globals, params, array elements (`AddressOf arr(i)`), and type fields (`AddressOf obj\field`). Doesn't work on a custom type variable itself, use `Handle` for that.

## PtrPeekInt / PtrPokeInt / PtrPeekFloat / PtrPokeFloat

```
value% = PtrPeekInt ( address )
PtrPokeInt address, value%
value# = PtrPeekFloat ( address )
PtrPokeFloat address, value#
```

Reads or writes the value at a raw memory `address`, such as one returned by `AddressOf`.

* Pointers to Locals/params die when the function returns.
* Pointers into an array can be invalidated by `Dim`'ing that array again.
* Pointers to type fields die when the object is `Delete`d.

## OffsetOf

```
offset% = OffsetOf ( TypeName\field )
```

Returns the byte offset of `field` within `TypeName`, as a constant `Int`. Unlike `AddressOf`, this doesn't need a live instance, as it works directly off the type declaration

```
Type MyType
	Field A%
	Field B$
	Field C#
End Type

debuglog OffsetOf(MyType\A)   ; 0
debuglog OffsetOf(MyType\B)   ; 4
debuglog OffsetOf(MyType\C)   ; 8
```

Combine with `AddressOf` and `PtrPeekInt`/`PtrPokeInt` to reach a field from a raw object address instead of going through `\field` directly:

```
Local obj.MyType = New MyType
Local base% = AddressOf obj\A
Local bOffset% = OffsetOf(MyType\B)

PtrPokeInt base% + bOffset%, 123
debuglog obj\B   ; 123
```
# Baseclass of computations 
_provides a number of base class functions which are inherited by line, sum, group etc_
See lib/base.libsonnet
```
       note(n):: self + { note: n },
        segment(k, v)::
            local elt = { [k]: v };
            if std.objectHas(self, "segments") then
                local segs = self.segments + [{ [k]: v }];
                self + { segments: segs }
            else
                self + { segments: [ { [k]: v } ] },
        reverse_sign():: self + { "reverse-sign": true },
        suppress_if_zero():: self + { "suppress-if-zero": true },
        zero_if_less_than_zero():: self + { "zero-if": "less-than-zero" },
        zero_if_greater_than_zero():: self + { "zero-if": "greater-than-zero" },
```

## reverse_sign()
## note(n)
## segment(k, v)
Each call adds a separate _Dimension_
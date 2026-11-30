# User Defined Type

## Struct

`struct` is composite data type.
It can contain some fields, and these fields can be access through `.` operator.

```veryl,playground
module ModuleA {
    struct StructA {
        member_a: bit    ,
        member_b: bit<10>,
        member_c: u32    ,
    }

    var a: StructA;

    assign a.member_a = 0;
    assign a.member_b = 1;
    assign a.member_c = 2;
}
```

<div class="warning">
You can define `struct` data types within module and package declarations but not interface declaration.
</div>

## Enum

`enum` is enumerable type.
It has some named variant, and the value of `enum` can be set to the one of them.
The variant name can be specified by `[enum name]::[variant name]`.
Each variant has the corresponding integral value.
The value can be specified by `=`.
Otherwise, it is assigned automatically.

```veryl,playground
module A {
    enum EnumA: logic<2> {
        member_a,
        member_b,
        member_c = 3,
    }

    var a: EnumA;

    assign a = EnumA::member_a;
}
```

If the type of `enum` is omitted, `logic` is used as the default base type and its width will be inferred from the variants automatically.
`logic<_>` or `bit<_>` can be used to specify the base type explicitly.

```veryl,playground
module A {
    // base type: logic
    // width: 2
    enum EnumA {
        member_a,
        member_b,
        member_c = 3,
    }

    // base type: bit
    // width: 3
    enum EnumB: bit<_> {
        member_d = 4,
        member_e,
        member_f,
    }
}
```

An `enum` is strongly typed like SystemVerilog.
A value which is not of the same `enum` type, such as a `logic` value or a variant of another `enum`, can't be assigned to an `enum` variable without an explicit [type cast](../04_expression/10_type_cast.md).
On the other hand, an `enum` value can be assigned to an integral variable as is.

```veryl,playground
module A (
    i_a: input  logic<2>,
    o_a: output logic<2>,
) {
    enum EnumA: logic<2> {
        member_a,
        member_b,
    }

    var a: EnumA;

    // assign a = i_a; // error: mismatch_type
    assign a   = i_a as EnumA;
    assign o_a = a;
}
```

<div class="warning">
You can define `enum` data types within module and package declarations but not interface declarations.
</div>

### Enum Encoding

By default, the value of each variant is assigned sequentially if it is omitted.
If you want to specify value encoding, `#[enum_encoding]` attribute can be used.
The available encodings are here:

* `sequential`
* `onehot`
* `gray`

```veryl,playground
module A {
    #[enum_encoding(sequential)]
    enum EnumA {
        member_a,
    }

    #[enum_encoding(onehot)]
    enum EnumB {
        member_a,
    }

    #[enum_encoding(gray)]
    enum EnumC {
        member_a,
    }
}
```

## Union

A Veryl `union` is a packed, untagged sum type and is transpiled to SystemVerilog's `packed union`.
Each  union variant should have the same packed width as each other union variant.

```veryl,playground
module A {
    union UnionA {
        variant_a: logic<8>      ,
        variant_b: logic<2, 4>   ,
        variant_c: logic<4, 2>   ,
        variant_d: logic<2, 2, 2>,
    }
    var a: UnionA;
    assign a.variant_a = 8'haa;
}
```

<div class="warning">
You can define `union` data types within module and package declarations but not interface declarations.
</div>

## Typedef

The `type` keyword can be used to define a type alias to scalar or array types.

```veryl,playground
module A {
    type word_t    = logic <16>     ;
    type regfile_t = word_t     [16];
    type octbyte   = bit   <8>  [8] ;
}
```

## Design Goals

The hprose was created as a lightweight, self-describing, semi-text, compact, dynamic-typed, language-neutral, platform-neutral protocol. 

The hprose protocol has the following design goals:

* It must be self-describe, not require IDL or external schema definitions.
* It must be human-readable except the original binary data, even if there is a little difficult.
* It must be as compact as possible.
* It must be as fast as possible.
* It must be language-independent.
* It must be platform-neutral.
* It must support recursive types.
* It must support Unicode strings.
* It must support 8-bit binary data without escaping or using attachments.
* It must support encryption, compression, signature, and transaction context envelopes.

## Serialization Format

Hprose Serialization has 7 value types:

1. Integer (32-bit signed int)
2. Long (unlimited long integer)
3. Double (float, double or decimal)
4. Boolean
5. UTF8-Char (16-bit unicode char, UTF8 format, 1-3 bytes)
6. Null
7. Empty (empty string, empty byte[])

5 simple reference types:

1. Date
2. Time
3. Bytes
4. String
5. Guid

and 3 recursive reference types:

1. List
2. Map
3. Object

Each type is represented by one or more tags, or as a start. Each tag is one byte.

### Integer

If the integer n satisfies 0 <= n <= 9, the serialization data is 0x30 + n.

The other integer is represented like this:

    i<n>;

`<n>` is the string representation of n.

For example:

    0                        # int 0
    8                        # int 8
    i1234567;                # int 1234567
    i-128;                   # int -128

### Long

The long integer n is represented like this:

    l<n>;

`<n>` is the string representation of n.

For example:

    l1234567890987654321;    # long 1234567890987654321
    l-987654321234567890;    # long -987654321234567890

### Double

If the double n is NaN, the serialization data is:

    N

If the double n is Positive Infinity, the serialization data is:

    I+

If the double n is Negative Infinity, the serialization data is:

    I-

The other double n is represented like this:

    d<n>;

`<n>` is the string representation of n.

For example:

    N                        # NaN
    I+                       # Infinity
    I-                       # -Infinity
    d3.1415926535898;        # double 3.1415926535898
    l-0.1;                   # double -0.1

### Boolean

    t                        # true
    f                        # false

### UTF8 Char

Todo...

### Null

Todo...

### Empty

Todo...

### Date

Todo...

### Time

Todo...

### Bytes

Todo...

### String

Todo...

### Guid

Todo...

### List

Todo...

### Map

Todo...

### Object

Todo...

### Ref

Todo...

## RPC Procotol
  
Todo...

### Call

Todo...

### Reply

Todo...

## Formal Definitions

Todo...

## API Implemention

Todo...

## Copyright and Licensing

Todo...

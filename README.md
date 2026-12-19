# Rattle project

Rattle is a Rust-like language in which a function states what it promises
and the build checks a proof that it does.

| Path | Contents |
|---|---|
| `src/lib.rt` | The code and its contract |
| `specs/Lib.antt` | The definitions the contract uses |
| `proofs/Lib.antt` | The proof |
| `BUILD.bazel` | The crate's name and kind |

The crate follows the example in the Rattle guide
(`rattle/docs/GUIDE.md` in the Rattle repository), which is the place to
read next.

## Building

Rattle is a research preview. Its toolchain runs on x86-64 Linux only and is
built from source, so this project is edited here and built there. From a
Bazel module that has Rattle as `@rattle` (the Rattle repository's
`tests/outside` folder shows how to set one up):

```
bazel build //:larger
```

A build that passes has checked the proof. To try an idea before proving
it, write `?` for the unfinished part of a proof and the build prints what
it still needs.

This starter was written from the guide and has not been built by the
builder itself.

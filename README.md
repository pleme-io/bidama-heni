# bidama-heni

heni (変異): mutation — mutation testing for a blue package: each literal find/replace (exactly once) runs in its own fresh copy, first on BLUE_PATH, after an unmutated control; caught / survived / refused / blind, non-zero unless every mutation is caught

heni (変異): a blue bidama: mutation — mutation testing for a blue package

## Use

In a project's Bluefile:

```
source("bidama-heni", "github:pleme-io/bidama-heni", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("heni", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/heni/heni.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/heni` with its history.

# oasis

Shared root namespace for OASIS documents. It declares `OASIS` and nothing else; a package named `oasis-x` extends it with `OASIS.X`.

## Laws

- `OASIS` is an uninhabited namespace. A package named `oasis-x` declares `OASIS.X` beneath it and depends on this package.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/banner-dark-theme.svg">
    <img src="logo/banner-light-theme.svg" alt="dbdcx" width="180">
  </picture>
</p>
<p align="center"><strong>HUD: U.S. Affordable Housing</strong></p>

---

A [dbdcx](https://github.com/dbdcx/dbdc-extension-sdk) extension. The public housing buildings and the properties with
low-income housing tax credits in the United States, from the Department of Housing and Urban Development.
[More](docs/hud.md).

```sql
SELECT * FROM hud_lihtc(ARRAY[-95.6, 29.6, -95.2, 29.9]) LIMIT 10
```

```sh
bazel build //:hud   # bazel-bin/hud.wasm
bazel test //...
```

`dbdcx.yaml` declares the extension. A tag `v<version>` publishes a signed release, with the workflow of the SDK.

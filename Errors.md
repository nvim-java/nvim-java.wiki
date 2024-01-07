
## :no_entry: `Unknown purl type: openvsx`

<details>

<summary>Solution</summary>

This is not related to `nvim-java` but you can solve it by updating `mason.nvim` plugin.

Case of this error is, mason-registry recently added packages from openvsx registry. However, old mason.nvim plugin does not know how to process this registry type.

</details>
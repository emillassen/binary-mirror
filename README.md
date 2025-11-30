# binary-mirror

This repository serves as a **mirror for unfree or large binaries** needed for Nix packaging.  
It allows Nix expressions to fetch specific versions of binaries reliably without committing large files to the main Nix repository.

---

## Usage

For each binary, we create a **GitHub Release** containing the versioned file.  
You can reference it in your `default.nix` (or `flake.nix`) using `fetchurl`.  

Example for VueScan:

```nix
src = fetchurl {
  url = "https://github.com/<user>/binary-mirror/releases/download/v-vuescan-9.8.49.13/vuex64-9.8.49.13.tgz";
  sha256 = "sha256-<hash>";
};

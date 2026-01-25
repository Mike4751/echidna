# Building Echidna Binary from Mike4751/echidna Fork

This guide explains how to build a distributable echidna binary with the patched hevm that fixes ABI parsing issues.

## Changes Made

### 1. stack.yaml (for local development)
Points to Mike4751/hevm with fixes:
```yaml
extra-deps:
- git: https://github.com/Mike4751/hevm.git
  commit: af8d0890814da157d6324350470880e708aaa7a1
```

### 2. flake.nix (for Nix/GitHub Actions builds)
Updated hevm source:
```nix
hevm = pkgs: pkgs.lib.pipe
  (pkgs.haskellPackages.callCabal2nix "hevm" (pkgs.fetchFromGitHub {
    owner = "Mike4751";
    repo = "hevm";
    rev = "af8d0890814da157d6324350470880e708aaa7a1";
    sha256 = "sha256-Ke8iQMFASEX01r9Or1bvW4O6VcE2b6xldmexowBb/g0=";
  }) { secp256k1 = pkgs.secp256k1; })
```

**Note:** The sha256 hash needs to be calculated. Run `nix build` and Nix will output the correct hash when it fails.

## Steps to Enable GitHub Actions Builds

### Step 1: Enable Actions on the Fork

1. Go to https://github.com/Mike4751/echidna/settings/actions
2. Under "Actions permissions", select **"Allow all actions and reusable workflows"**
3. Click **Save**

### Step 2: Calculate the Correct flake.nix sha256

On a machine with Nix installed:
```bash
cd /tmp/echidna
nix build .#echidna 2>&1 | grep "got:"
```

The output will show:
```
error: hash mismatch in fixed-output derivation
  specified: sha256-AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=
  got:       sha256-ACTUAL_HASH_HERE
```

Update `flake.nix` with the correct hash.

### Step 3: Commit and Push Changes

```bash
cd /tmp/echidna
git add flake.nix stack.yaml
git commit -m "Use Mike4751/hevm with ABI parsing fixes

- Fix TryFromException for large array lengths (hevm#979)
- Fix internal error for enum types like Order.OrderType (hevm#980)

hevm commit: af8d0890814da157d6324350470880e708aaa7a1"

git push origin master
```

### Step 4: Trigger the Build

**Option A: Push to master** (triggers CI build, not release)
- The push to master will trigger the `release.yml` workflow
- Artifacts will be available in the Actions tab

**Option B: Create a release tag** (triggers full release with binaries)
```bash
git tag v2.3.1-guardian
git push origin v2.3.1-guardian
```

This creates:
- Draft GitHub release
- Signed binaries for:
  - Linux x86_64
  - Linux aarch64
  - macOS x86_64
  - macOS aarch64

### Step 5: Download Artifacts

After the workflow completes:

1. Go to https://github.com/Mike4751/echidna/actions
2. Click on the completed workflow run
3. Download artifacts:
   - `echidna-redistributable-x86_64-linux`
   - `echidna-redistributable-aarch64-linux`
   - `echidna-redistributable-x86_64-macos`
   - `echidna-redistributable-aarch64-macos`

Or if you created a tag, go to Releases and download from there.

## Alternative: Manual Local Build

### macOS (with Homebrew dependencies)
```bash
cd /tmp/echidna
stack build --extra-lib-dirs=/opt/homebrew/lib --extra-include-dirs=/opt/homebrew/include
```

Binary location:
```
/tmp/echidna/.stack-work/install/aarch64-osx/*/9.8.4/bin/echidna
```

### Linux (with system dependencies)
```bash
sudo apt-get install libsecp256k1-dev libff-dev libgmp-dev
cd /tmp/echidna
stack build
```

## Workflow Files

The build uses these GitHub Actions workflows:
- `.github/workflows/release.yml` - Main release workflow
- `.github/workflows/ci.yml` - CI tests

Key build command in release.yml:
```yaml
- name: Build redistributable echidna
  run: |
    nix build ".#packages.${NIX_SYSTEM}.echidna-redistributable"
    tar -czf "echidna-$VERSION-$TUPLE.tar.gz" -C ./redistributable/bin/ echidna
```

## Fixes Included

This build includes fixes for:

1. **hevm#979** - TryFromException when parsing large array lengths
   - Commit: `84963be2`
   - Prevents crash when ABI contains oversized array length values

2. **hevm#980** - Internal error for user-defined enum types
   - Commit: `af8d0890`
   - Handles `Order.OrderType` and similar enum types in function signatures

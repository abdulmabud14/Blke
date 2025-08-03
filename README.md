https://github.com/abdulmabud14/Blke.git
https://github.com/abdulmabud14/Blke.git.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yamlSkip to content
Navigation Menu
Sign in
Foundation-Devices
/
passport2
Public
Code
Issues
3
Pull requests
5
Actions
Commit 85f4588
FoundationKen
FoundationKen
committed
on Jul 12, 2022
Verified
Initial commit for v2.x.x series firmware
main
·
v2.3.8
v2.0.1
0 parents  commit 
85f4588
Some content is hidden
Large Commits have some content hidden by default. Use the searchbox below for content that may be hidden.
19,582 files changed
+8771757
-0
lines changed
Search within code
 
‎.githooks/pre-commit
+29
Lines changed: 29 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,29 @@
#!/bin/bash
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
RESULTS=$(find . -name '*.py' -exec grep -H fake_it[\ ]*=[\ ]*True {} +)
LEN=`expr length "$RESULTS"`
echo $RESULTS
# echo $LEN
if [[ $LEN -gt 0 ]]; then
  echo
  echo -e "\n======================================================" >&2
  echo -e "ERROR: Never commit code with fake seeds or passwords!" >&2
  echo -e "======================================================\n" >&2
  exit 1
fi
# Check lints
echo Running lints...
just ports/stm32/lint
if [ $? -eq 0 ]
then
  echo -e "Lint succeeded."
  exit 0
else
  echo -e "\n=======================================================" >&2
  echo -e "Lint failed.  Fix the issues shown above and try again." >&2
  echo -e "=======================================================\n" >&2
  exit 1
fi
‎.github/workflows/validate_and_build.yaml
+182
Lines changed: 182 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,182 @@
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
#
# validate_and_build.yaml - GitHub actions for Passport
name: Validate and Build
on: [push]
jobs:
  lint-py:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Set up Python 3.9
      uses: actions/setup-python@v2
      with:
        python-version: '3.9'
        cache: 'pip'
    - name: Install pycodestyle
      run: pip install pycodestyle
    - name: Run pycodestyle
      run: |
        STYLE_TEMP=$(mktemp)
        
        if ! pycodestyle --exclude trezor-firmware,unused_modules,graphics.py,translations --statistics ports/stm32/boards/Passport > "$STYLE_TEMP"
        then
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(E[[:digit:]]\+\) \(.*\)$/::error file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(W[[:digit:]]\+\) \(.*\)$/::warning file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
        exit 1
        fi
  lint-c:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Analysing the code
      uses: jidicula/clang-format-action@7f6b4bf5a7eb211c0872364ccd8072ff8a77ac44
      with:
        clang-format-version: '10'
        check-path: ./ports/stm32
        exclude-regex: trezor-firmware
      continue-on-error: true
  lint-reuse:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: REUSE Compliance Check
      uses: fsfe/reuse-action@v1
      continue-on-error: true
  build-firmware:
    runs-on: ubuntu-20.04
    needs: [lint-py, lint-c, lint-reuse]
    services:
      registry:
        image: registry:2
        ports:
          - 5000:5000
    steps:
    - name: Checkout
      uses: actions/checkout@v2
      with:
        fetch-depth: 0
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1
      with:
        driver-opts: network=host
    - name: Cache Docker layers
      uses: actions/cache@v2
      with:
        path: /tmp/.buildx-cache
        key: ${{ runner.os }}-buildx-${{ github.sha }}
        restore-keys: |
          ${{ runner.os }}-buildx-
    - name: Build the dependency Docker image
      uses: docker/build-push-action@v2
      with:
        push: true
        tags: localhost:5000/foundation-devices/firmware-builder:${{ github.sha }}
        cache-from: type=local,src=/tmp/.buildx-cache
        cache-to: type=local,dest=/tmp/.buildx-cache
    - name: Setup just
      uses: extractions/setup-just@aa5d15c144db4585980a44ebfdd2cf337c4f14cb
    #     - name: Build the mono firmware
    #       run: |
    #         echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
    #         version=$(cat version.txt)
    #         just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" mono
    #       env:
    #         SIGNING_KEY: ${{ secrets.UserSigningKey }}
    #         D_BASE: localhost:5000/
    #     - name: Upload unsigned mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO.bin
    #         path: ports/stm32/build-Passport/firmware-MONO.bin
    #     - name: Upload signed mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO-key-user.bin
    #         path: ports/stm32/build-Passport/firmware-MONO-key-user.bin
    - name: Clean firmware between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean
      env:
        D_BASE: localhost:5000/
    - name: Build the color firmware
      run: |
        echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
        version=$(cat version.txt)
        just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" color
      env:
        SIGNING_KEY: ${{ secrets.UserSigningKey }}
        D_BASE: localhost:5000/
    - name: Upload unsigned color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR.bin
        path: ports/stm32/build-Passport/firmware-COLOR.bin
    - name: Upload signed color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR-key-user.bin
        path: ports/stm32/build-Passport/firmware-COLOR-key-user.bin
    #     - name: Build the mono bootloader
    #       run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader mono
    #       env:
    #         D_BASE: localhost:5000/
    #     - name: Upload mono bootloader
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: bootloader-MONO.bin
    #         path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-MONO.bin
    - name: Clean bootloader between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean-bootloader
      env:
        D_BASE: localhost:5000/
    - name: Build the color bootloader
      run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader color
      env:
        D_BASE: localhost:5000/
    - name: Upload color bootloader
      uses: actions/upload-artifact@v2
      with:
        name: bootloader-COLOR.bin
        path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-COLOR.bin
    - name: Build and make tools available
      run: just DOCKER_REGISTRY_BASE="$D_BASE" tools
      env:
        D_BASE: localhost:5000/
    #     - name: Build the mono simulator
    #       run: |
    #         just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
    #         just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator mono
    #       env:
    #         D_BASE: localhost:5000/
    - name: Build the color simulator
      run: |
        just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
        just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator color
      env:
        D_BASE: localhost:5000/
‎.gitignore
+104
Lines changed: 104 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,104 @@
# Compiled Sources
###################
*.o
*.a
*.elf
*.bin
*.map
*.hex
*.dis
*.exe
*.d
lextab.py
yacctab.py
# Packages
############
# Logs and Databases
######################
*.log
# VIM Swap Files
######################
*.swp
*.swo
*.swn
*.swi
*.swj
*.swk
*.swl
*.swm
# VIM Session Files
######################
Session.vim
# CTags files
######################
tags
TAGS
# Build directories
######################
build/
build-*/
# Test failure outputs
######################
tests/*.exp
tests/*.out
tests/results/*
# Python cache files
######################
__pycache__/
*.pyc
.pytest_cache/
# Customized Makefile/project overrides
######################
GNUmakefile
user.props
ports/javascript/node_modules
# Generated rst files
######################
genrst/
# MacOS desktop metadata files
######################
.DS_Store
ports/stm32/boards/Passport/tools/add-secrets/x86/release/
ports/stm32/secrets*
ports/stm32/boards/Passport/bootloader/version_info.c
ports/stm32/boards/Passport/bootloader/secrets*
*.pem
.vscode
ports/unix/passport-mpy
simulator/work/microsd/backups/
simulator/snapshots/
*.gif
simulator/ENV/
simulator/work/
ports/stm32/ditto/ditto-component-library.json
ports/stm32/ditto/index.js
ports/stm32/ditto/Envoy \+ PP Clean Start.json
ports/stm32/boards/Passport/bootloader/dev-secrets/
0 commit comments
Comments
0
 (0)
Please sign in to comment.
Copied! 6 files remain.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yamlSkip to content
Navigation Menu
Sign in
Foundation-Devices
/
passport2
Public
Code
Issues
3
Pull requests
5
Actions
Commit 85f4588
FoundationKen
FoundationKen
committed
on Jul 12, 2022
Verified
Initial commit for v2.x.x series firmware
main
·
v2.3.8
v2.0.1
0 parents  commit 
85f4588
Some content is hidden
Large Commits have some content hidden by default. Use the searchbox below for content that may be hidden.
19,582 files changed
+8771757
-0
lines changed
Search within code
 
‎.githooks/pre-commit
+29
Lines changed: 29 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,29 @@
#!/bin/bash
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
RESULTS=$(find . -name '*.py' -exec grep -H fake_it[\ ]*=[\ ]*True {} +)
LEN=`expr length "$RESULTS"`
echo $RESULTS
# echo $LEN
if [[ $LEN -gt 0 ]]; then
  echo
  echo -e "\n======================================================" >&2
  echo -e "ERROR: Never commit code with fake seeds or passwords!" >&2
  echo -e "======================================================\n" >&2
  exit 1
fi
# Check lints
echo Running lints...
just ports/stm32/lint
if [ $? -eq 0 ]
then
  echo -e "Lint succeeded."
  exit 0
else
  echo -e "\n=======================================================" >&2
  echo -e "Lint failed.  Fix the issues shown above and try again." >&2
  echo -e "=======================================================\n" >&2
  exit 1
fi
‎.github/workflows/validate_and_build.yaml
+182
Lines changed: 182 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,182 @@
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
#
# validate_and_build.yaml - GitHub actions for Passport
name: Validate and Build
on: [push]
jobs:
  lint-py:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Set up Python 3.9
      uses: actions/setup-python@v2
      with:
        python-version: '3.9'
        cache: 'pip'
    - name: Install pycodestyle
      run: pip install pycodestyle
    - name: Run pycodestyle
      run: |
        STYLE_TEMP=$(mktemp)
        
        if ! pycodestyle --exclude trezor-firmware,unused_modules,graphics.py,translations --statistics ports/stm32/boards/Passport > "$STYLE_TEMP"
        then
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(E[[:digit:]]\+\) \(.*\)$/::error file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(W[[:digit:]]\+\) \(.*\)$/::warning file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
        exit 1
        fi
  lint-c:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Analysing the code
      uses: jidicula/clang-format-action@7f6b4bf5a7eb211c0872364ccd8072ff8a77ac44
      with:
        clang-format-version: '10'
        check-path: ./ports/stm32
        exclude-regex: trezor-firmware
      continue-on-error: true
  lint-reuse:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: REUSE Compliance Check
      uses: fsfe/reuse-action@v1
      continue-on-error: true
  build-firmware:
    runs-on: ubuntu-20.04
    needs: [lint-py, lint-c, lint-reuse]
    services:
      registry:
        image: registry:2
        ports:
          - 5000:5000
    steps:
    - name: Checkout
      uses: actions/checkout@v2
      with:
        fetch-depth: 0
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1
      with:
        driver-opts: network=host
    - name: Cache Docker layers
      uses: actions/cache@v2
      with:
        path: /tmp/.buildx-cache
        key: ${{ runner.os }}-buildx-${{ github.sha }}
        restore-keys: |
          ${{ runner.os }}-buildx-
    - name: Build the dependency Docker image
      uses: docker/build-push-action@v2
      with:
        push: true
        tags: localhost:5000/foundation-devices/firmware-builder:${{ github.sha }}
        cache-from: type=local,src=/tmp/.buildx-cache
        cache-to: type=local,dest=/tmp/.buildx-cache
    - name: Setup just
      uses: extractions/setup-just@aa5d15c144db4585980a44ebfdd2cf337c4f14cb
    #     - name: Build the mono firmware
    #       run: |
    #         echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
    #         version=$(cat version.txt)
    #         just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" mono
    #       env:
    #         SIGNING_KEY: ${{ secrets.UserSigningKey }}
    #         D_BASE: localhost:5000/
    #     - name: Upload unsigned mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO.bin
    #         path: ports/stm32/build-Passport/firmware-MONO.bin
    #     - name: Upload signed mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO-key-user.bin
    #         path: ports/stm32/build-Passport/firmware-MONO-key-user.bin
    - name: Clean firmware between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean
      env:
        D_BASE: localhost:5000/
    - name: Build the color firmware
      run: |
        echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
        version=$(cat version.txt)
        just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" color
      env:
        SIGNING_KEY: ${{ secrets.UserSigningKey }}
        D_BASE: localhost:5000/
    - name: Upload unsigned color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR.bin
        path: ports/stm32/build-Passport/firmware-COLOR.bin
    - name: Upload signed color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR-key-user.bin
        path: ports/stm32/build-Passport/firmware-COLOR-key-user.bin
    #     - name: Build the mono bootloader
    #       run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader mono
    #       env:
    #         D_BASE: localhost:5000/
    #     - name: Upload mono bootloader
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: bootloader-MONO.bin
    #         path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-MONO.bin
    - name: Clean bootloader between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean-bootloader
      env:
        D_BASE: localhost:5000/
    - name: Build the color bootloader
      run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader color
      env:
        D_BASE: localhost:5000/
    - name: Upload color bootloader
      uses: actions/upload-artifact@v2
      with:
        name: bootloader-COLOR.bin
        path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-COLOR.bin
    - name: Build and make tools available
      run: just DOCKER_REGISTRY_BASE="$D_BASE" tools
      env:
        D_BASE: localhost:5000/
    #     - name: Build the mono simulator
    #       run: |
    #         just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
    #         just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator mono
    #       env:
    #         D_BASE: localhost:5000/
    - name: Build the color simulator
      run: |
        just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
        just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator color
      env:
        D_BASE: localhost:5000/
‎.gitignore
+104
Lines changed: 104 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,104 @@
# Compiled Sources
###################
*.o
*.a
*.elf
*.bin
*.map
*.hex
*.dis
*.exe
*.d
lextab.py
yacctab.py
# Packages
############
# Logs and Databases
######################
*.log
# VIM Swap Files
######################
*.swp
*.swo
*.swn
*.swi
*.swj
*.swk
*.swl
*.swm
# VIM Session Files
######################
Session.vim
# CTags files
######################
tags
TAGS
# Build directories
######################
build/
build-*/
# Test failure outputs
######################
tests/*.exp
tests/*.out
tests/results/*
# Python cache files
######################
__pycache__/
*.pyc
.pytest_cache/
# Customized Makefile/project overrides
######################
GNUmakefile
user.props
ports/javascript/node_modules
# Generated rst files
######################
genrst/
# MacOS desktop metadata files
######################
.DS_Store
ports/stm32/boards/Passport/tools/add-secrets/x86/release/
ports/stm32/secrets*
ports/stm32/boards/Passport/bootloader/version_info.c
ports/stm32/boards/Passport/bootloader/secrets*
*.pem
.vscode
ports/unix/passport-mpy
simulator/work/microsd/backups/
simulator/snapshots/
*.gif
simulator/ENV/
simulator/work/
ports/stm32/ditto/ditto-component-library.json
ports/stm32/ditto/index.js
ports/stm32/ditto/Envoy \+ PP Clean Start.json
ports/stm32/boards/Passport/bootloader/dev-secrets/
0 commit comments
Comments
0
 (0)
Please sign in to comment.
Copied! 6 files remain.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yamlSkip to content
Navigation Menu
Sign in
Foundation-Devices
/
passport2
Public
Code
Issues
3
Pull requests
5
Actions
Commit 85f4588
FoundationKen
FoundationKen
committed
on Jul 12, 2022
Verified
Initial commit for v2.x.x series firmware
main
·
v2.3.8
v2.0.1
0 parents  commit 
85f4588
Some content is hidden
Large Commits have some content hidden by default. Use the searchbox below for content that may be hidden.
19,582 files changed
+8771757
-0
lines changed
Search within code
 
‎.githooks/pre-commit
+29
Lines changed: 29 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,29 @@
#!/bin/bash
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
RESULTS=$(find . -name '*.py' -exec grep -H fake_it[\ ]*=[\ ]*True {} +)
LEN=`expr length "$RESULTS"`
echo $RESULTS
# echo $LEN
if [[ $LEN -gt 0 ]]; then
  echo
  echo -e "\n======================================================" >&2
  echo -e "ERROR: Never commit code with fake seeds or passwords!" >&2
  echo -e "======================================================\n" >&2
  exit 1
fi
# Check lints
echo Running lints...
just ports/stm32/lint
if [ $? -eq 0 ]
then
  echo -e "Lint succeeded."
  exit 0
else
  echo -e "\n=======================================================" >&2
  echo -e "Lint failed.  Fix the issues shown above and try again." >&2
  echo -e "=======================================================\n" >&2
  exit 1
fi
‎.github/workflows/validate_and_build.yaml
+182
Lines changed: 182 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,182 @@
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
#
# validate_and_build.yaml - GitHub actions for Passport
name: Validate and Build
on: [push]
jobs:
  lint-py:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Set up Python 3.9
      uses: actions/setup-python@v2
      with:
        python-version: '3.9'
        cache: 'pip'
    - name: Install pycodestyle
      run: pip install pycodestyle
    - name: Run pycodestyle
      run: |
        STYLE_TEMP=$(mktemp)
        
        if ! pycodestyle --exclude trezor-firmware,unused_modules,graphics.py,translations --statistics ports/stm32/boards/Passport > "$STYLE_TEMP"
        then
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(E[[:digit:]]\+\) \(.*\)$/::error file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(W[[:digit:]]\+\) \(.*\)$/::warning file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
        exit 1
        fi
  lint-c:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Analysing the code
      uses: jidicula/clang-format-action@7f6b4bf5a7eb211c0872364ccd8072ff8a77ac44
      with:
        clang-format-version: '10'
        check-path: ./ports/stm32
        exclude-regex: trezor-firmware
      continue-on-error: true
  lint-reuse:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: REUSE Compliance Check
      uses: fsfe/reuse-action@v1
      continue-on-error: true
  build-firmware:
    runs-on: ubuntu-20.04
    needs: [lint-py, lint-c, lint-reuse]
    services:
      registry:
        image: registry:2
        ports:
          - 5000:5000
    steps:
    - name: Checkout
      uses: actions/checkout@v2
      with:
        fetch-depth: 0
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1
      with:
        driver-opts: network=host
    - name: Cache Docker layers
      uses: actions/cache@v2
      with:
        path: /tmp/.buildx-cache
        key: ${{ runner.os }}-buildx-${{ github.sha }}
        restore-keys: |
          ${{ runner.os }}-buildx-
    - name: Build the dependency Docker image
      uses: docker/build-push-action@v2
      with:
        push: true
        tags: localhost:5000/foundation-devices/firmware-builder:${{ github.sha }}
        cache-from: type=local,src=/tmp/.buildx-cache
        cache-to: type=local,dest=/tmp/.buildx-cache
    - name: Setup just
      uses: extractions/setup-just@aa5d15c144db4585980a44ebfdd2cf337c4f14cb
    #     - name: Build the mono firmware
    #       run: |
    #         echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
    #         version=$(cat version.txt)
    #         just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" mono
    #       env:
    #         SIGNING_KEY: ${{ secrets.UserSigningKey }}
    #         D_BASE: localhost:5000/
    #     - name: Upload unsigned mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO.bin
    #         path: ports/stm32/build-Passport/firmware-MONO.bin
    #     - name: Upload signed mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO-key-user.bin
    #         path: ports/stm32/build-Passport/firmware-MONO-key-user.bin
    - name: Clean firmware between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean
      env:
        D_BASE: localhost:5000/
    - name: Build the color firmware
      run: |
        echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
        version=$(cat version.txt)
        just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" color
      env:
        SIGNING_KEY: ${{ secrets.UserSigningKey }}
        D_BASE: localhost:5000/
    - name: Upload unsigned color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR.bin
        path: ports/stm32/build-Passport/firmware-COLOR.bin
    - name: Upload signed color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR-key-user.bin
        path: ports/stm32/build-Passport/firmware-COLOR-key-user.bin
    #     - name: Build the mono bootloader
    #       run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader mono
    #       env:
    #         D_BASE: localhost:5000/
    #     - name: Upload mono bootloader
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: bootloader-MONO.bin
    #         path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-MONO.bin
    - name: Clean bootloader between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean-bootloader
      env:
        D_BASE: localhost:5000/
    - name: Build the color bootloader
      run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader color
      env:
        D_BASE: localhost:5000/
    - name: Upload color bootloader
      uses: actions/upload-artifact@v2
      with:
        name: bootloader-COLOR.bin
        path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-COLOR.bin
    - name: Build and make tools available
      run: just DOCKER_REGISTRY_BASE="$D_BASE" tools
      env:
        D_BASE: localhost:5000/
    #     - name: Build the mono simulator
    #       run: |
    #         just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
    #         just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator mono
    #       env:
    #         D_BASE: localhost:5000/
    - name: Build the color simulator
      run: |
        just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
        just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator color
      env:
        D_BASE: localhost:5000/
‎.gitignore
+104
Lines changed: 104 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,104 @@
# Compiled Sources
###################
*.o
*.a
*.elf
*.bin
*.map
*.hex
*.dis
*.exe
*.d
lextab.py
yacctab.py
# Packages
############
# Logs and Databases
######################
*.log
# VIM Swap Files
######################
*.swp
*.swo
*.swn
*.swi
*.swj
*.swk
*.swl
*.swm
# VIM Session Files
######################
Session.vim
# CTags files
######################
tags
TAGS
# Build directories
######################
build/
build-*/
# Test failure outputs
######################
tests/*.exp
tests/*.out
tests/results/*
# Python cache files
######################
__pycache__/
*.pyc
.pytest_cache/
# Customized Makefile/project overrides
######################
GNUmakefile
user.props
ports/javascript/node_modules
# Generated rst files
######################
genrst/
# MacOS desktop metadata files
######################
.DS_Store
ports/stm32/boards/Passport/tools/add-secrets/x86/release/
ports/stm32/secrets*
ports/stm32/boards/Passport/bootloader/version_info.c
ports/stm32/boards/Passport/bootloader/secrets*
*.pem
.vscode
ports/unix/passport-mpy
simulator/work/microsd/backups/
simulator/snapshots/
*.gif
simulator/ENV/
simulator/work/
ports/stm32/ditto/ditto-component-library.json
ports/stm32/ditto/index.js
ports/stm32/ditto/Envoy \+ PP Clean Start.json
ports/stm32/boards/Passport/bootloader/dev-secrets/
0 commit comments
Comments
0
 (0)
Please sign in to comment.
Copied! 6 files remain.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build..github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yamlSkip to content
Navigation Menu
Sign in
Foundation-Devices
/
passport2
Public
Code
Issues
3
Pull requests
5
Actions
Commit 85f4588
FoundationKen
FoundationKen
committed
on Jul 12, 2022
Verified
Initial commit for v2.x.x series firmware
main
·
v2.3.8
v2.0.1
0 parents  commit 
85f4588
Some content is hidden
Large Commits have some content hidden by default. Use the searchbox below for content that may be hidden.
19,582 files changed
+8771757
-0
lines changed
Search within code
 
‎.githooks/pre-commit
+29
Lines changed: 29 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,29 @@
#!/bin/bash
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
RESULTS=$(find . -name '*.py' -exec grep -H fake_it[\ ]*=[\ ]*True {} +)
LEN=`expr length "$RESULTS"`
echo $RESULTS
# echo $LEN
if [[ $LEN -gt 0 ]]; then
  echo
  echo -e "\n======================================================" >&2
  echo -e "ERROR: Never commit code with fake seeds or passwords!" >&2
  echo -e "======================================================\n" >&2
  exit 1
fi
# Check lints
echo Running lints...
just ports/stm32/lint
if [ $? -eq 0 ]
then
  echo -e "Lint succeeded."
  exit 0
else
  echo -e "\n=======================================================" >&2
  echo -e "Lint failed.  Fix the issues shown above and try again." >&2
  echo -e "=======================================================\n" >&2
  exit 1
fi
‎.github/workflows/validate_and_build.yaml
+182
Lines changed: 182 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,182 @@
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
#
# validate_and_build.yaml - GitHub actions for Passport
name: Validate and Build
on: [push]
jobs:
  lint-py:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Set up Python 3.9
      uses: actions/setup-python@v2
      with:
        python-version: '3.9'
        cache: 'pip'
    - name: Install pycodestyle
      run: pip install pycodestyle
    - name: Run pycodestyle
      run: |
        STYLE_TEMP=$(mktemp)
        
        if ! pycodestyle --exclude trezor-firmware,unused_modules,graphics.py,translations --statistics ports/stm32/boards/Passport > "$STYLE_TEMP"
        then
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(E[[:digit:]]\+\) \(.*\)$/::error file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(W[[:digit:]]\+\) \(.*\)$/::warning file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
        exit 1
        fi
  lint-c:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Analysing the code
      uses: jidicula/clang-format-action@7f6b4bf5a7eb211c0872364ccd8072ff8a77ac44
      with:
        clang-format-version: '10'
        check-path: ./ports/stm32
        exclude-regex: trezor-firmware
      continue-on-error: true
  lint-reuse:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: REUSE Compliance Check
      uses: fsfe/reuse-action@v1
      continue-on-error: true
  build-firmware:
    runs-on: ubuntu-20.04
    needs: [lint-py, lint-c, lint-reuse]
    services:
      registry:
        image: registry:2
        ports:
          - 5000:5000
    steps:
    - name: Checkout
      uses: actions/checkout@v2
      with:
        fetch-depth: 0
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1
      with:
        driver-opts: network=host
    - name: Cache Docker layers
      uses: actions/cache@v2
      with:
        path: /tmp/.buildx-cache
        key: ${{ runner.os }}-buildx-${{ github.sha }}
        restore-keys: |
          ${{ runner.os }}-buildx-
    - name: Build the dependency Docker image
      uses: docker/build-push-action@v2
      with:
        push: true
        tags: localhost:5000/foundation-devices/firmware-builder:${{ github.sha }}
        cache-from: type=local,src=/tmp/.buildx-cache
        cache-to: type=local,dest=/tmp/.buildx-cache
    - name: Setup just
      uses: extractions/setup-just@aa5d15c144db4585980a44ebfdd2cf337c4f14cb
    #     - name: Build the mono firmware
    #       run: |
    #         echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
    #         version=$(cat version.txt)
    #         just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" mono
    #       env:
    #         SIGNING_KEY: ${{ secrets.UserSigningKey }}
    #         D_BASE: localhost:5000/
    #     - name: Upload unsigned mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO.bin
    #         path: ports/stm32/build-Passport/firmware-MONO.bin
    #     - name: Upload signed mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO-key-user.bin
    #         path: ports/stm32/build-Passport/firmware-MONO-key-user.bin
    - name: Clean firmware between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean
      env:
        D_BASE: localhost:5000/
    - name: Build the color firmware
      run: |
        echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
        version=$(cat version.txt)
        just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" color
      env:
        SIGNING_KEY: ${{ secrets.UserSigningKey }}
        D_BASE: localhost:5000/
    - name: Upload unsigned color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR.bin
        path: ports/stm32/build-Passport/firmware-COLOR.bin
    - name: Upload signed color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR-key-user.bin
        path: ports/stm32/build-Passport/firmware-COLOR-key-user.bin
    #     - name: Build the mono bootloader
    #       run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader mono
    #       env:
    #         D_BASE: localhost:5000/
    #     - name: Upload mono bootloader
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: bootloader-MONO.bin
    #         path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-MONO.bin
    - name: Clean bootloader between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean-bootloader
      env:
        D_BASE: localhost:5000/
    - name: Build the color bootloader
      run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader color
      env:
        D_BASE: localhost:5000/
    - name: Upload color bootloader
      uses: actions/upload-artifact@v2
      with:
        name: bootloader-COLOR.bin
        path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-COLOR.bin
    - name: Build and make tools available
      run: just DOCKER_REGISTRY_BASE="$D_BASE" tools
      env:
        D_BASE: localhost:5000/
    #     - name: Build the mono simulator
    #       run: |
    #         just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
    #         just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator mono
    #       env:
    #         D_BASE: localhost:5000/
    - name: Build the color simulator
      run: |
        just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
        just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator color
      env:
        D_BASE: localhost:5000/
‎.gitignore
+104
Lines changed: 104 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,104 @@
# Compiled Sources
###################
*.o
*.a
*.elf
*.bin
*.map
*.hex
*.dis
*.exe
*.d
lextab.py
yacctab.py
# Packages
############
# Logs and Databases
######################
*.log
# VIM Swap Files
######################
*.swp
*.swo
*.swn
*.swi
*.swj
*.swk
*.swl
*.swm
# VIM Session Files
######################
Session.vim
# CTags files
######################
tags
TAGS
# Build directories
######################
build/
build-*/
# Test failure outputs
######################
tests/*.exp
tests/*.out
tests/results/*
# Python cache files
######################
__pycache__/
*.pyc
.pytest_cache/
# Customized Makefile/project overrides
######################
GNUmakefile
user.props
ports/javascript/node_modules
# Generated rst files
######################
genrst/
# MacOS desktop metadata files
######################
.DS_Store
ports/stm32/boards/Passport/tools/add-secrets/x86/release/
ports/stm32/secrets*
ports/stm32/boards/Passport/bootloader/version_info.c
ports/stm32/boards/Passport/bootloader/secrets*
*.pem
.vscode
ports/unix/passport-mpy
simulator/work/microsd/backups/
simulator/snapshots/
*.gif
simulator/ENV/
simulator/work/
ports/stm32/ditto/ditto-component-library.json
ports/stm32/ditto/index.js
ports/stm32/ditto/Envoy \+ PP Clean Start.json
ports/stm32/boards/Passport/bootloader/dev-secrets/
0 commit comments
Comments
0
 (0)
Please sign in to comment.
Copied! 6 files remain.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yamlSkip to content
Navigation Menu
Sign in
Foundation-Devices
/
passport2
Public
Code
Issues
3
Pull requests
5
Actions
Commit 85f4588
FoundationKen
FoundationKen
committed
on Jul 12, 2022
Verified
Initial commit for v2.x.x series firmware
main
·
v2.3.8
v2.0.1
0 parents  commit 
85f4588
Some content is hidden
Large Commits have some content hidden by default. Use the searchbox below for content that may be hidden.
19,582 files changed
+8771757
-0
lines changed
Search within code
 
‎.githooks/pre-commit
+29
Lines changed: 29 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,29 @@
#!/bin/bash
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
RESULTS=$(find . -name '*.py' -exec grep -H fake_it[\ ]*=[\ ]*True {} +)
LEN=`expr length "$RESULTS"`
echo $RESULTS
# echo $LEN
if [[ $LEN -gt 0 ]]; then
  echo
  echo -e "\n======================================================" >&2
  echo -e "ERROR: Never commit code with fake seeds or passwords!" >&2
  echo -e "======================================================\n" >&2
  exit 1
fi
# Check lints
echo Running lints...
just ports/stm32/lint
if [ $? -eq 0 ]
then
  echo -e "Lint succeeded."
  exit 0
else
  echo -e "\n=======================================================" >&2
  echo -e "Lint failed.  Fix the issues shown above and try again." >&2
  echo -e "=======================================================\n" >&2
  exit 1
fi
‎.github/workflows/validate_and_build.yaml
+182
Lines changed: 182 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,182 @@
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
#
# validate_and_build.yaml - GitHub actions for Passport
name: Validate and Build
on: [push]
jobs:
  lint-py:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Set up Python 3.9
      uses: actions/setup-python@v2
      with:
        python-version: '3.9'
        cache: 'pip'
    - name: Install pycodestyle
      run: pip install pycodestyle
    - name: Run pycodestyle
      run: |
        STYLE_TEMP=$(mktemp)
        
        if ! pycodestyle --exclude trezor-firmware,unused_modules,graphics.py,translations --statistics ports/stm32/boards/Passport > "$STYLE_TEMP"
        then
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(E[[:digit:]]\+\) \(.*\)$/::error file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(W[[:digit:]]\+\) \(.*\)$/::warning file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
        exit 1
        fi
  lint-c:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Analysing the code
      uses: jidicula/clang-format-action@7f6b4bf5a7eb211c0872364ccd8072ff8a77ac44
      with:
        clang-format-version: '10'
        check-path: ./ports/stm32
        exclude-regex: trezor-firmware
      continue-on-error: true
  lint-reuse:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: REUSE Compliance Check
      uses: fsfe/reuse-action@v1
      continue-on-error: true
  build-firmware:
    runs-on: ubuntu-20.04
    needs: [lint-py, lint-c, lint-reuse]
    services:
      registry:
        image: registry:2
        ports:
          - 5000:5000
    steps:
    - name: Checkout
      uses: actions/checkout@v2
      with:
        fetch-depth: 0
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1
      with:
        driver-opts: network=host
    - name: Cache Docker layers
      uses: actions/cache@v2
      with:
        path: /tmp/.buildx-cache
        key: ${{ runner.os }}-buildx-${{ github.sha }}
        restore-keys: |
          ${{ runner.os }}-buildx-
    - name: Build the dependency Docker image
      uses: docker/build-push-action@v2
      with:
        push: true
        tags: localhost:5000/foundation-devices/firmware-builder:${{ github.sha }}
        cache-from: type=local,src=/tmp/.buildx-cache
        cache-to: type=local,dest=/tmp/.buildx-cache
    - name: Setup just
      uses: extractions/setup-just@aa5d15c144db4585980a44ebfdd2cf337c4f14cb
    #     - name: Build the mono firmware
    #       run: |
    #         echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
    #         version=$(cat version.txt)
    #         just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" mono
    #       env:
    #         SIGNING_KEY: ${{ secrets.UserSigningKey }}
    #         D_BASE: localhost:5000/
    #     - name: Upload unsigned mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO.bin
    #         path: ports/stm32/build-Passport/firmware-MONO.bin
    #     - name: Upload signed mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO-key-user.bin
    #         path: ports/stm32/build-Passport/firmware-MONO-key-user.bin
    - name: Clean firmware between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean
      env:
        D_BASE: localhost:5000/
    - name: Build the color firmware
      run: |
        echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
        version=$(cat version.txt)
        just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" color
      env:
        SIGNING_KEY: ${{ secrets.UserSigningKey }}
        D_BASE: localhost:5000/
    - name: Upload unsigned color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR.bin
        path: ports/stm32/build-Passport/firmware-COLOR.bin
    - name: Upload signed color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR-key-user.bin
        path: ports/stm32/build-Passport/firmware-COLOR-key-user.bin
    #     - name: Build the mono bootloader
    #       run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader mono
    #       env:
    #         D_BASE: localhost:5000/
    #     - name: Upload mono bootloader
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: bootloader-MONO.bin
    #         path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-MONO.bin
    - name: Clean bootloader between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean-bootloader
      env:
        D_BASE: localhost:5000/
    - name: Build the color bootloader
      run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader color
      env:
        D_BASE: localhost:5000/
    - name: Upload color bootloader
      uses: actions/upload-artifact@v2
      with:
        name: bootloader-COLOR.bin
        path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-COLOR.bin
    - name: Build and make tools available
      run: just DOCKER_REGISTRY_BASE="$D_BASE" tools
      env:
        D_BASE: localhost:5000/
    #     - name: Build the mono simulator
    #       run: |
    #         just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
    #         just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator mono
    #       env:
    #         D_BASE: localhost:5000/
    - name: Build the color simulator
      run: |
        just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
        just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator color
      env:
        D_BASE: localhost:5000/
‎.gitignore
+104
Lines changed: 104 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,104 @@
# Compiled Sources
###################
*.o
*.a
*.elf
*.bin
*.map
*.hex
*.dis
*.exe
*.d
lextab.py
yacctab.py
# Packages
############
# Logs and Databases
######################
*.log
# VIM Swap Files
######################
*.swp
*.swo
*.swn
*.swi
*.swj
*.swk
*.swl
*.swm
# VIM Session Files
######################
Session.vim
# CTags files
######################
tags
TAGS
# Build directories
######################
build/
build-*/
# Test failure outputs
######################
tests/*.exp
tests/*.out
tests/results/*
# Python cache files
######################
__pycache__/
*.pyc
.pytest_cache/
# Customized Makefile/project overrides
######################
GNUmakefile
user.props
ports/javascript/node_modules
# Generated rst files
######################
genrst/
# MacOS desktop metadata files
######################
.DS_Store
ports/stm32/boards/Passport/tools/add-secrets/x86/release/
ports/stm32/secrets*
ports/stm32/boards/Passport/bootloader/version_info.c
ports/stm32/boards/Passport/bootloader/secrets*
*.pem
.vscode
ports/unix/passport-mpy
simulator/work/microsd/backups/
simulator/snapshots/
*.gif
simulator/ENV/
simulator/work/
ports/stm32/ditto/ditto-component-library.json
ports/stm32/ditto/index.js
ports/stm32/ditto/Envoy \+ PP Clean Start.json
ports/stm32/boards/Passport/bootloader/dev-secrets/
0 commit comments
Comments
0
 (0)
Please sign in to comment.
Copied! 6 files remain.github/workflows/validate_and_build.yamlSkip to content
Navigation Menu
Sign in
Foundation-Devices
/
passport2
Public
Code
Issues
3
Pull requests
5
Actions
Commit 85f4588
FoundationKen
FoundationKen
committed
on Jul 12, 2022
Verified
Initial commit for v2.x.x series firmware
main
·
v2.3.8
v2.0.1
0 parents  commit 
85f4588
Some content is hidden
Large Commits have some content hidden by default. Use the searchbox below for content that may be hidden.
19,582 files changed
+8771757
-0
lines changed
Search within code
 
‎.githooks/pre-commit
+29
Lines changed: 29 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,29 @@
#!/bin/bash
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
RESULTS=$(find . -name '*.py' -exec grep -H fake_it[\ ]*=[\ ]*True {} +)
LEN=`expr length "$RESULTS"`
echo $RESULTS
# echo $LEN
if [[ $LEN -gt 0 ]]; then
  echo
  echo -e "\n======================================================" >&2
  echo -e "ERROR: Never commit code with fake seeds or passwords!" >&2
  echo -e "======================================================\n" >&2
  exit 1
fi
# Check lints
echo Running lints...
just ports/stm32/lint
if [ $? -eq 0 ]
then
  echo -e "Lint succeeded."
  exit 0
else
  echo -e "\n=======================================================" >&2
  echo -e "Lint failed.  Fix the issues shown above and try again." >&2
  echo -e "=======================================================\n" >&2
  exit 1
fi
‎.github/workflows/validate_and_build.yaml
+182
Lines changed: 182 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,182 @@
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
#
# validate_and_build.yaml - GitHub actions for Passport
name: Validate and Build
on: [push]
jobs:
  lint-py:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Set up Python 3.9
      uses: actions/setup-python@v2
      with:
        python-version: '3.9'
        cache: 'pip'
    - name: Install pycodestyle
      run: pip install pycodestyle
    - name: Run pycodestyle
      run: |
        STYLE_TEMP=$(mktemp)
        
        if ! pycodestyle --exclude trezor-firmware,unused_modules,graphics.py,translations --statistics ports/stm32/boards/Passport > "$STYLE_TEMP"
        then
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(E[[:digit:]]\+\) \(.*\)$/::error file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(W[[:digit:]]\+\) \(.*\)$/::warning file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
        exit 1
        fi
  lint-c:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Analysing the code
      uses: jidicula/clang-format-action@7f6b4bf5a7eb211c0872364ccd8072ff8a77ac44
      with:
        clang-format-version: '10'
        check-path: ./ports/stm32
        exclude-regex: trezor-firmware
      continue-on-error: true
  lint-reuse:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: REUSE Compliance Check
      uses: fsfe/reuse-action@v1
      continue-on-error: true
  build-firmware:
    runs-on: ubuntu-20.04
    needs: [lint-py, lint-c, lint-reuse]
    services:
      registry:
        image: registry:2
        ports:
          - 5000:5000
    steps:
    - name: Checkout
      uses: actions/checkout@v2
      with:
        fetch-depth: 0
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1
      with:
        driver-opts: network=host
    - name: Cache Docker layers
      uses: actions/cache@v2
      with:
        path: /tmp/.buildx-cache
        key: ${{ runner.os }}-buildx-${{ github.sha }}
        restore-keys: |
          ${{ runner.os }}-buildx-
    - name: Build the dependency Docker image
      uses: docker/build-push-action@v2
      with:
        push: true
        tags: localhost:5000/foundation-devices/firmware-builder:${{ github.sha }}
        cache-from: type=local,src=/tmp/.buildx-cache
        cache-to: type=local,dest=/tmp/.buildx-cache
    - name: Setup just
      uses: extractions/setup-just@aa5d15c144db4585980a44ebfdd2cf337c4f14cb
    #     - name: Build the mono firmware
    #       run: |
    #         echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
    #         version=$(cat version.txt)
    #         just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" mono
    #       env:
    #         SIGNING_KEY: ${{ secrets.UserSigningKey }}
    #         D_BASE: localhost:5000/
    #     - name: Upload unsigned mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO.bin
    #         path: ports/stm32/build-Passport/firmware-MONO.bin
    #     - name: Upload signed mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO-key-user.bin
    #         path: ports/stm32/build-Passport/firmware-MONO-key-user.bin
    - name: Clean firmware between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean
      env:
        D_BASE: localhost:5000/
    - name: Build the color firmware
      run: |
        echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
        version=$(cat version.txt)
        just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" color
      env:
        SIGNING_KEY: ${{ secrets.UserSigningKey }}
        D_BASE: localhost:5000/
    - name: Upload unsigned color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR.bin
        path: ports/stm32/build-Passport/firmware-COLOR.bin
    - name: Upload signed color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR-key-user.bin
        path: ports/stm32/build-Passport/firmware-COLOR-key-user.bin
    #     - name: Build the mono bootloader
    #       run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader mono
    #       env:
    #         D_BASE: localhost:5000/
    #     - name: Upload mono bootloader
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: bootloader-MONO.bin
    #         path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-MONO.bin
    - name: Clean bootloader between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean-bootloader
      env:
        D_BASE: localhost:5000/
    - name: Build the color bootloader
      run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader color
      env:
        D_BASE: localhost:5000/
    - name: Upload color bootloader
      uses: actions/upload-artifact@v2
      with:
        name: bootloader-COLOR.bin
        path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-COLOR.bin
    - name: Build and make tools available
      run: just DOCKER_REGISTRY_BASE="$D_BASE" tools
      env:
        D_BASE: localhost:5000/
    #     - name: Build the mono simulator
    #       run: |
    #         just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
    #         just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator mono
    #       env:
    #         D_BASE: localhost:5000/
    - name: Build the color simulator
      run: |
        just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
        just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator color
      env:
        D_BASE: localhost:5000/
‎.gitignore
+104
Lines changed: 104 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,104 @@
# Compiled Sources
###################
*.o
*.a
*.elf
*.bin
*.map
*.hex
*.dis
*.exe
*.d
lextab.py
yacctab.py
# Packages
############
# Logs and Databases
######################
*.log
# VIM Swap Files
######################
*.swp
*.swo
*.swn
*.swi
*.swj
*.swk
*.swl
*.swm
# VIM Session Files
######################
Session.vim
# CTags files
######################
tags
TAGS
# Build directories
######################
build/
build-*/
# Test failure outputs
######################
tests/*.exp
tests/*.out
tests/results/*
# Python cache files
######################
__pycache__/
*.pyc
.pytest_cache/
# Customized Makefile/project overrides
######################
GNUmakefile
user.props
ports/javascript/node_modules
# Generated rst files
######################
genrst/
# MacOS desktop metadata files
######################
.DS_Store
ports/stm32/boards/Passport/tools/add-secrets/x86/release/
ports/stm32/secrets*
ports/stm32/boards/Passport/bootloader/version_info.c
ports/stm32/boards/Passport/bootloader/secrets*
*.pem
.vscode
ports/unix/passport-mpy
simulator/work/microsd/backups/
simulator/snapshots/
*.gif
simulator/ENV/
simulator/work/
ports/stm32/ditto/ditto-component-library.json
ports/stm32/ditto/index.js
ports/stm32/ditto/Envoy \+ PP Clean Start.json
ports/stm32/boards/Passport/bootloader/dev-secrets/
0 commit comments
Comments
0
 (0)
Please sign in to comment.
Copied! 6 files remain.github/workflows/validate_and_build.yamlSkip to content
Navigation Menu
Sign in
Foundation-Devices
/
passport2
Public
Code
Issues
3
Pull requests
5
Actions
Commit 85f4588
FoundationKen
FoundationKen
committed
on Jul 12, 2022
Verified
Initial commit for v2.x.x series firmware
main
·
v2.3.8
v2.0.1
0 parents  commit 
85f4588
Some content is hidden
Large Commits have some content hidden by default. Use the searchbox below for content that may be hidden.
19,582 files changed
+8771757
-0
lines changed
Search within code
 
‎.githooks/pre-commit
+29
Lines changed: 29 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,29 @@
#!/bin/bash
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
RESULTS=$(find . -name '*.py' -exec grep -H fake_it[\ ]*=[\ ]*True {} +)
LEN=`expr length "$RESULTS"`
echo $RESULTS
# echo $LEN
if [[ $LEN -gt 0 ]]; then
  echo
  echo -e "\n======================================================" >&2
  echo -e "ERROR: Never commit code with fake seeds or passwords!" >&2
  echo -e "======================================================\n" >&2
  exit 1
fi
# Check lints
echo Running lints...
just ports/stm32/lint
if [ $? -eq 0 ]
then
  echo -e "Lint succeeded."
  exit 0
else
  echo -e "\n=======================================================" >&2
  echo -e "Lint failed.  Fix the issues shown above and try again." >&2
  echo -e "=======================================================\n" >&2
  exit 1
fi
‎.github/workflows/validate_and_build.yaml
+182
Lines changed: 182 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,182 @@
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
#
# validate_and_build.yaml - GitHub actions for Passport
name: Validate and Build
on: [push]
jobs:
  lint-py:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Set up Python 3.9
      uses: actions/setup-python@v2
      with:
        python-version: '3.9'
        cache: 'pip'
    - name: Install pycodestyle
      run: pip install pycodestyle
    - name: Run pycodestyle
      run: |
        STYLE_TEMP=$(mktemp)
        
        if ! pycodestyle --exclude trezor-firmware,unused_modules,graphics.py,translations --statistics ports/stm32/boards/Passport > "$STYLE_TEMP"
        then
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(E[[:digit:]]\+\) \(.*\)$/::error file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(W[[:digit:]]\+\) \(.*\)$/::warning file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
        exit 1
        fi
  lint-c:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Analysing the code
      uses: jidicula/clang-format-action@7f6b4bf5a7eb211c0872364ccd8072ff8a77ac44
      with:
        clang-format-version: '10'
        check-path: ./ports/stm32
        exclude-regex: trezor-firmware
      continue-on-error: true
  lint-reuse:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: REUSE Compliance Check
      uses: fsfe/reuse-action@v1
      continue-on-error: true
  build-firmware:
    runs-on: ubuntu-20.04
    needs: [lint-py, lint-c, lint-reuse]
    services:
      registry:
        image: registry:2
        ports:
          - 5000:5000
    steps:
    - name: Checkout
      uses: actions/checkout@v2
      with:
        fetch-depth: 0
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1
      with:
        driver-opts: network=host
    - name: Cache Docker layers
      uses: actions/cache@v2
      with:
        path: /tmp/.buildx-cache
        key: ${{ runner.os }}-buildx-${{ github.sha }}
        restore-keys: |
          ${{ runner.os }}-buildx-
    - name: Build the dependency Docker image
      uses: docker/build-push-action@v2
      with:
        push: true
        tags: localhost:5000/foundation-devices/firmware-builder:${{ github.sha }}
        cache-from: type=local,src=/tmp/.buildx-cache
        cache-to: type=local,dest=/tmp/.buildx-cache
    - name: Setup just
      uses: extractions/setup-just@aa5d15c144db4585980a44ebfdd2cf337c4f14cb
    #     - name: Build the mono firmware
    #       run: |
    #         echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
    #         version=$(cat version.txt)
    #         just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" mono
    #       env:
    #         SIGNING_KEY: ${{ secrets.UserSigningKey }}
    #         D_BASE: localhost:5000/
    #     - name: Upload unsigned mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO.bin
    #         path: ports/stm32/build-Passport/firmware-MONO.bin
    #     - name: Upload signed mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO-key-user.bin
    #         path: ports/stm32/build-Passport/firmware-MONO-key-user.bin
    - name: Clean firmware between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean
      env:
        D_BASE: localhost:5000/
    - name: Build the color firmware
      run: |
        echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
        version=$(cat version.txt)
        just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" color
      env:
        SIGNING_KEY: ${{ secrets.UserSigningKey }}
        D_BASE: localhost:5000/
    - name: Upload unsigned color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR.bin
        path: ports/stm32/build-Passport/firmware-COLOR.bin
    - name: Upload signed color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR-key-user.bin
        path: ports/stm32/build-Passport/firmware-COLOR-key-user.bin
    #     - name: Build the mono bootloader
    #       run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader mono
    #       env:
    #         D_BASE: localhost:5000/
    #     - name: Upload mono bootloader
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: bootloader-MONO.bin
    #         path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-MONO.bin
    - name: Clean bootloader between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean-bootloader
      env:
        D_BASE: localhost:5000/
    - name: Build the color bootloader
      run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader color
      env:
        D_BASE: localhost:5000/
    - name: Upload color bootloader
      uses: actions/upload-artifact@v2
      with:
        name: bootloader-COLOR.bin
        path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-COLOR.bin
    - name: Build and make tools available
      run: just DOCKER_REGISTRY_BASE="$D_BASE" tools
      env:
        D_BASE: localhost:5000/
    #     - name: Build the mono simulator
    #       run: |
    #         just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
    #         just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator mono
    #       env:
    #         D_BASE: localhost:5000/
    - name: Build the color simulator
      run: |
        just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
        just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator color
      env:
        D_BASE: localhost:5000/
‎.gitignore
+104
Lines changed: 104 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,104 @@
# Compiled Sources
###################
*.o
*.a
*.elf
*.bin
*.map
*.hex
*.dis
*.exe
*.d
lextab.py
yacctab.py
# Packages
############
# Logs and Databases
######################
*.log
# VIM Swap Files
######################
*.swp
*.swo
*.swn
*.swi
*.swj
*.swk
*.swl
*.swm
# VIM Session Files
######################
Session.vim
# CTags files
######################
tags
TAGS
# Build directories
######################
build/
build-*/
# Test failure outputs
######################
tests/*.exp
tests/*.out
tests/results/*
# Python cache files
######################
__pycache__/
*.pyc
.pytest_cache/
# Customized Makefile/project overrides
######################
GNUmakefile
user.props
ports/javascript/node_modules
# Generated rst files
######################
genrst/
# MacOS desktop metadata files
######################
.DS_Store
ports/stm32/boards/Passport/tools/add-secrets/x86/release/
ports/stm32/secrets*
ports/stm32/boards/Passport/bootloader/version_info.c
ports/stm32/boards/Passport/bootloader/secrets*
*.pem
.vscode
ports/unix/passport-mpy
simulator/work/microsd/backups/
simulator/snapshots/
*.gif
simulator/ENV/
simulator/work/
ports/stm32/ditto/ditto-component-library.json
ports/stm32/ditto/index.js
ports/stm32/ditto/Envoy \+ PP Clean Start.json
ports/stm32/boards/Passport/bootloader/dev-secrets/
0 commit comments
Comments
0
 (0)
Please sign in to comment.
Copied! 6 files remain.github/workflows/validate_and_build.yamlSkip to content
Navigation Menu
Sign in
Foundation-Devices
/
passport2
Public
Code
Issues
3
Pull requests
5
Actions
Commit 85f4588
FoundationKen
FoundationKen
committed
on Jul 12, 2022
Verified
Initial commit for v2.x.x series firmware
main
·
v2.3.8
v2.0.1
0 parents  commit 
85f4588
Some content is hidden
Large Commits have some content hidden by default. Use the searchbox below for content that may be hidden.
19,582 files changed
+8771757
-0
lines changed
Search within code
 
‎.githooks/pre-commit
+29
Lines changed: 29 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,29 @@
#!/bin/bash
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
RESULTS=$(find . -name '*.py' -exec grep -H fake_it[\ ]*=[\ ]*True {} +)
LEN=`expr length "$RESULTS"`
echo $RESULTS
# echo $LEN
if [[ $LEN -gt 0 ]]; then
  echo
  echo -e "\n======================================================" >&2
  echo -e "ERROR: Never commit code with fake seeds or passwords!" >&2
  echo -e "======================================================\n" >&2
  exit 1
fi
# Check lints
echo Running lints...
just ports/stm32/lint
if [ $? -eq 0 ]
then
  echo -e "Lint succeeded."
  exit 0
else
  echo -e "\n=======================================================" >&2
  echo -e "Lint failed.  Fix the issues shown above and try again." >&2
  echo -e "=======================================================\n" >&2
  exit 1
fi
‎.github/workflows/validate_and_build.yaml
+182
Lines changed: 182 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,182 @@
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
#
# validate_and_build.yaml - GitHub actions for Passport
name: Validate and Build
on: [push]
jobs:
  lint-py:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Set up Python 3.9
      uses: actions/setup-python@v2
      with:
        python-version: '3.9'
        cache: 'pip'
    - name: Install pycodestyle
      run: pip install pycodestyle
    - name: Run pycodestyle
      run: |
        STYLE_TEMP=$(mktemp)
        
        if ! pycodestyle --exclude trezor-firmware,unused_modules,graphics.py,translations --statistics ports/stm32/boards/Passport > "$STYLE_TEMP"
        then
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(E[[:digit:]]\+\) \(.*\)$/::error file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(W[[:digit:]]\+\) \(.*\)$/::warning file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
        exit 1
        fi
  lint-c:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Analysing the code
      uses: jidicula/clang-format-action@7f6b4bf5a7eb211c0872364ccd8072ff8a77ac44
      with:
        clang-format-version: '10'
        check-path: ./ports/stm32
        exclude-regex: trezor-firmware
      continue-on-error: true
  lint-reuse:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: REUSE Compliance Check
      uses: fsfe/reuse-action@v1
      continue-on-error: true
  build-firmware:
    runs-on: ubuntu-20.04
    needs: [lint-py, lint-c, lint-reuse]
    services:
      registry:
        image: registry:2
        ports:
          - 5000:5000
    steps:
    - name: Checkout
      uses: actions/checkout@v2
      with:
        fetch-depth: 0
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1
      with:
        driver-opts: network=host
    - name: Cache Docker layers
      uses: actions/cache@v2
      with:
        path: /tmp/.buildx-cache
        key: ${{ runner.os }}-buildx-${{ github.sha }}
        restore-keys: |
          ${{ runner.os }}-buildx-
    - name: Build the dependency Docker image
      uses: docker/build-push-action@v2
      with:
        push: true
        tags: localhost:5000/foundation-devices/firmware-builder:${{ github.sha }}
        cache-from: type=local,src=/tmp/.buildx-cache
        cache-to: type=local,dest=/tmp/.buildx-cache
    - name: Setup just
      uses: extractions/setup-just@aa5d15c144db4585980a44ebfdd2cf337c4f14cb
    #     - name: Build the mono firmware
    #       run: |
    #         echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
    #         version=$(cat version.txt)
    #         just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" mono
    #       env:
    #         SIGNING_KEY: ${{ secrets.UserSigningKey }}
    #         D_BASE: localhost:5000/
    #     - name: Upload unsigned mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO.bin
    #         path: ports/stm32/build-Passport/firmware-MONO.bin
    #     - name: Upload signed mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO-key-user.bin
    #         path: ports/stm32/build-Passport/firmware-MONO-key-user.bin
    - name: Clean firmware between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean
      env:
        D_BASE: localhost:5000/
    - name: Build the color firmware
      run: |
        echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
        version=$(cat version.txt)
        just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" color
      env:
        SIGNING_KEY: ${{ secrets.UserSigningKey }}
        D_BASE: localhost:5000/
    - name: Upload unsigned color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR.bin
        path: ports/stm32/build-Passport/firmware-COLOR.bin
    - name: Upload signed color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR-key-user.bin
        path: ports/stm32/build-Passport/firmware-COLOR-key-user.bin
    #     - name: Build the mono bootloader
    #       run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader mono
    #       env:
    #         D_BASE: localhost:5000/
    #     - name: Upload mono bootloader
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: bootloader-MONO.bin
    #         path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-MONO.bin
    - name: Clean bootloader between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean-bootloader
      env:
        D_BASE: localhost:5000/
    - name: Build the color bootloader
      run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader color
      env:
        D_BASE: localhost:5000/
    - name: Upload color bootloader
      uses: actions/upload-artifact@v2
      with:
        name: bootloader-COLOR.bin
        path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-COLOR.bin
    - name: Build and make tools available
      run: just DOCKER_REGISTRY_BASE="$D_BASE" tools
      env:
        D_BASE: localhost:5000/
    #     - name: Build the mono simulator
    #       run: |
    #         just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
    #         just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator mono
    #       env:
    #         D_BASE: localhost:5000/
    - name: Build the color simulator
      run: |
        just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
        just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator color
      env:
        D_BASE: localhost:5000/
‎.gitignore
+104
Lines changed: 104 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,104 @@
# Compiled Sources
###################
*.o
*.a
*.elf
*.bin
*.map
*.hex
*.dis
*.exe
*.d
lextab.py
yacctab.py
# Packages
############
# Logs and Databases
######################
*.log
# VIM Swap Files
######################
*.swp
*.swo
*.swn
*.swi
*.swj
*.swk
*.swl
*.swm
# VIM Session Files
######################
Session.vim
# CTags files
######################
tags
TAGS
# Build directories
######################
build/
build-*/
# Test failure outputs
######################
tests/*.exp
tests/*.out
tests/results/*
# Python cache files
######################
__pycache__/
*.pyc
.pytest_cache/
# Customized Makefile/project overrides
######################
GNUmakefile
user.props
ports/javascript/node_modules
# Generated rst files
######################
genrst/
# MacOS desktop metadata files
######################
.DS_Store
ports/stm32/boards/Passport/tools/add-secrets/x86/release/
ports/stm32/secrets*
ports/stm32/boards/Passport/bootloader/version_info.c
ports/stm32/boards/Passport/bootloader/secrets*
*.pem
.vscode
ports/unix/passport-mpy
simulator/work/microsd/backups/
simulator/snapshots/
*.gif
simulator/ENV/
simulator/work/
ports/stm32/ditto/ditto-component-library.json
ports/stm32/ditto/index.js
ports/stm32/ditto/Envoy \+ PP Clean Start.json
ports/stm32/boards/Passport/bootloader/dev-secrets/
0 commit comments
Comments
0
 (0)
Please sign in to comment.
Copied! 6 files remain.github/workflows/validate_and_build.yamlSkip to content
Navigation Menu
Sign in
Foundation-Devices
/
passport2
Public
Code
Issues
3
Pull requests
5
Actions
Commit 85f4588
FoundationKen
FoundationKen
committed
on Jul 12, 2022
Verified
Initial commit for v2.x.x series firmware
main
·
v2.3.8
v2.0.1
0 parents  commit 
85f4588
Some content is hidden
Large Commits have some content hidden by default. Use the searchbox below for content that may be hidden.
19,582 files changed
+8771757
-0
lines changed
Search within code
 
‎.githooks/pre-commit
+29
Lines changed: 29 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,29 @@
#!/bin/bash
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
RESULTS=$(find . -name '*.py' -exec grep -H fake_it[\ ]*=[\ ]*True {} +)
LEN=`expr length "$RESULTS"`
echo $RESULTS
# echo $LEN
if [[ $LEN -gt 0 ]]; then
  echo
  echo -e "\n======================================================" >&2
  echo -e "ERROR: Never commit code with fake seeds or passwords!" >&2
  echo -e "======================================================\n" >&2
  exit 1
fi
# Check lints
echo Running lints...
just ports/stm32/lint
if [ $? -eq 0 ]
then
  echo -e "Lint succeeded."
  exit 0
else
  echo -e "\n=======================================================" >&2
  echo -e "Lint failed.  Fix the issues shown above and try again." >&2
  echo -e "=======================================================\n" >&2
  exit 1
fi
‎.github/workflows/validate_and_build.yaml
+182
Lines changed: 182 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,182 @@
# SPDX-FileCopyrightText: 2021 Foundation Devices, Inc. <hello@foundationdevices.com>
# SPDX-License-Identifier: GPL-3.0-or-later
#
# validate_and_build.yaml - GitHub actions for Passport
name: Validate and Build
on: [push]
jobs:
  lint-py:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Set up Python 3.9
      uses: actions/setup-python@v2
      with:
        python-version: '3.9'
        cache: 'pip'
    - name: Install pycodestyle
      run: pip install pycodestyle
    - name: Run pycodestyle
      run: |
        STYLE_TEMP=$(mktemp)
        
        if ! pycodestyle --exclude trezor-firmware,unused_modules,graphics.py,translations --statistics ports/stm32/boards/Passport > "$STYLE_TEMP"
        then
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(E[[:digit:]]\+\) \(.*\)$/::error file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
          sed -n -e 's/^\(.*\.py\):\([[:digit:]]\+\):\([[:digit:]]\+\): \(W[[:digit:]]\+\) \(.*\)$/::warning file=\1,line=\2,col=\3,title=\4::\5/p' < "$STYLE_TEMP"
        exit 1
        fi
  lint-c:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: Analysing the code
      uses: jidicula/clang-format-action@7f6b4bf5a7eb211c0872364ccd8072ff8a77ac44
      with:
        clang-format-version: '10'
        check-path: ./ports/stm32
        exclude-regex: trezor-firmware
      continue-on-error: true
  lint-reuse:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
    - name: REUSE Compliance Check
      uses: fsfe/reuse-action@v1
      continue-on-error: true
  build-firmware:
    runs-on: ubuntu-20.04
    needs: [lint-py, lint-c, lint-reuse]
    services:
      registry:
        image: registry:2
        ports:
          - 5000:5000
    steps:
    - name: Checkout
      uses: actions/checkout@v2
      with:
        fetch-depth: 0
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1
      with:
        driver-opts: network=host
    - name: Cache Docker layers
      uses: actions/cache@v2
      with:
        path: /tmp/.buildx-cache
        key: ${{ runner.os }}-buildx-${{ github.sha }}
        restore-keys: |
          ${{ runner.os }}-buildx-
    - name: Build the dependency Docker image
      uses: docker/build-push-action@v2
      with:
        push: true
        tags: localhost:5000/foundation-devices/firmware-builder:${{ github.sha }}
        cache-from: type=local,src=/tmp/.buildx-cache
        cache-to: type=local,dest=/tmp/.buildx-cache
    - name: Setup just
      uses: extractions/setup-just@aa5d15c144db4585980a44ebfdd2cf337c4f14cb
    #     - name: Build the mono firmware
    #       run: |
    #         echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
    #         version=$(cat version.txt)
    #         just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" mono
    #       env:
    #         SIGNING_KEY: ${{ secrets.UserSigningKey }}
    #         D_BASE: localhost:5000/
    #     - name: Upload unsigned mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO.bin
    #         path: ports/stm32/build-Passport/firmware-MONO.bin
    #     - name: Upload signed mono firmware file
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: firmware-MONO-key-user.bin
    #         path: ports/stm32/build-Passport/firmware-MONO-key-user.bin
    - name: Clean firmware between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean
      env:
        D_BASE: localhost:5000/
    - name: Build the color firmware
      run: |
        echo "$SIGNING_KEY" > ports/stm32/signing_key.pem
        version=$(cat version.txt)
        just DOCKER_REGISTRY_BASE="$D_BASE" sign signing_key.pem "${version}" color
      env:
        SIGNING_KEY: ${{ secrets.UserSigningKey }}
        D_BASE: localhost:5000/
    - name: Upload unsigned color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR.bin
        path: ports/stm32/build-Passport/firmware-COLOR.bin
    - name: Upload signed color firmware file
      uses: actions/upload-artifact@v2
      with:
        name: firmware-COLOR-key-user.bin
        path: ports/stm32/build-Passport/firmware-COLOR-key-user.bin
    #     - name: Build the mono bootloader
    #       run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader mono
    #       env:
    #         D_BASE: localhost:5000/
    #     - name: Upload mono bootloader
    #       uses: actions/upload-artifact@v2
    #       with:
    #         name: bootloader-MONO.bin
    #         path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-MONO.bin
    - name: Clean bootloader between different screen builds
      run: just DOCKER_REGISTRY_BASE="$D_BASE" clean-bootloader
      env:
        D_BASE: localhost:5000/
    - name: Build the color bootloader
      run: just DOCKER_REGISTRY_BASE="$D_BASE" build-bootloader color
      env:
        D_BASE: localhost:5000/
    - name: Upload color bootloader
      uses: actions/upload-artifact@v2
      with:
        name: bootloader-COLOR.bin
        path: ports/stm32/boards/Passport/bootloader/arm/release/bootloader-COLOR.bin
    - name: Build and make tools available
      run: just DOCKER_REGISTRY_BASE="$D_BASE" tools
      env:
        D_BASE: localhost:5000/
    #     - name: Build the mono simulator
    #       run: |
    #         just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
    #         just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator mono
    #       env:
    #         D_BASE: localhost:5000/
    - name: Build the color simulator
      run: |
        just DOCKER_REGISTRY_BASE="$D_BASE" clean-simulator
        just DOCKER_REGISTRY_BASE="$D_BASE" build-simulator color
      env:
        D_BASE: localhost:5000/
‎.gitignore
+104
Lines changed: 104 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,104 @@
# Compiled Sources
###################
*.o
*.a
*.elf
*.bin
*.map
*.hex
*.dis
*.exe
*.d
lextab.py
yacctab.py
# Packages
############
# Logs and Databases
######################
*.log
# VIM Swap Files
######################
*.swp
*.swo
*.swn
*.swi
*.swj
*.swk
*.swl
*.swm
# VIM Session Files
######################
Session.vim
# CTags files
######################
tags
TAGS
# Build directories
######################
build/
build-*/
# Test failure outputs
######################
tests/*.exp
tests/*.out
tests/results/*
# Python cache files
######################
__pycache__/
*.pyc
.pytest_cache/
# Customized Makefile/project overrides
######################
GNUmakefile
user.props
ports/javascript/node_modules
# Generated rst files
######################
genrst/
# MacOS desktop metadata files
######################
.DS_Store
ports/stm32/boards/Passport/tools/add-secrets/x86/release/
ports/stm32/secrets*
ports/stm32/boards/Passport/bootloader/version_info.c
ports/stm32/boards/Passport/bootloader/secrets*
*.pem
.vscode
ports/unix/passport-mpy
simulator/work/microsd/backups/
simulator/snapshots/
*.gif
simulator/ENV/
simulator/work/
ports/stm32/ditto/ditto-component-library.json
ports/stm32/ditto/index.js
ports/stm32/ditto/Envoy \+ PP Clean Start.json
ports/stm32/boards/Passport/bootloader/dev-secrets/
0 commit comments
Comments
0
 (0)
Please sign in to comment.
Copied! 6 files remain.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build..github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml.github/workflows/validate_and_build.yaml# Blke

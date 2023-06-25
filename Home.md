This fork is primarily to hold a snapcraft build for `ghdl`. 

# Setup

Install some dependencies: 

```
$> sudo snap install snapcraft
$> sudo snap install multipass
```

Checkout the `snapcraft` branch. 

```
$> git checkout snapcraft
```

# Build 

Should be pretty straight forward:

```
$> snapcraft
```

This should create a new file `ghdl_3.0.0_amd64.snap` in your ghdl source directory. 

For testing, you can do: 

```
$> sudo snap install --dangerous ghdl_3.0.0_amd64.snap
```

# Release 

See here: 

https://snapcraft.io/docs/releasing-your-app

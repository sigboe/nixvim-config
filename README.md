
To test your configuration simply run the following command

```
nix run "github:sigboe/nixvim-config"
```

To add it to a nixos configuration

```nix
inputs.nixvim-config.url = "github:sigboe/nixvim-config";
```

```nix
{ inputs, system, ... }:
{
  # NixOS
  environment.systemPackages = [ inputs.nixvim-config.packages.${system}.default ];
  # Home Manager
  home.packages = [ inputs.nixvim-config.packages.${system}.default ];
}
```

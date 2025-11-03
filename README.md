# Renovate Config

Shared Renovate Bot Config Preset.

## Usage

Add the following to your `renovate.json` file:

```jsonc
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>calmripple/renovate-config"],

  // override any settings here
  "automerge": false
}
```

## Reference

[Renovate Docs](https://docs.renovatebot.com/config-presets/#grouporganization-level-presets)

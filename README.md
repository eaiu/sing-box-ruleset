# sing-box-ruleset

Automatically syncs `sing-box` JSON source rule-sets from [SukkaLab/ruleset.skk.moe](https://github.com/SukkaLab/ruleset.skk.moe) every day via GitHub Actions and compiles them into binary `.srs` rule-sets using official `sing-box`.

## Usage

Reference any compiled `.srs` file in `route.rule_set` with `"format": "binary"`:

```json
{
  "tag": "ai_non_ip",
  "type": "remote",
  "format": "binary",
  "url": "https://raw.githubusercontent.com/eaiu/sing-box-ruleset/main/non_ip/ai.srs",
  "update_interval": "72h"
}
```

## Directories

- `domainset/*.srs`
- `non_ip/*.srs`
- `ip/*.srs`

## Credits

All rule sources are maintained by [SukkaLab/ruleset.skk.moe](https://github.com/SukkaLab/ruleset.skk.moe).

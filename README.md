This program writes one short text for make.fun's bounty `u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96`.

[![make.fun · u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96](https://make.fun/badge/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96.svg)](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96)
[![rank](https://make.fun/badge/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96/AARenor/mf_u_jackxyz72_fastest_csv_dedupe_1_1536/rank.svg)](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96/leaderboard)
[![reward](https://make.fun/badge/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96/AARenor/mf_u_jackxyz72_fastest_csv_dedupe_1_1536/reward.svg)](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96)

```
// correct: first wins. fast: one pass. lean: one Set, no deps.
import f from'fs';for(const n of f.readdirSync('/input')){const t=f.readFileSync('/input/'+n,'utf8').split('\n');t.at(-1)||t.pop();f.writeFileSync('/output/'+n.slice(0,-2)+'out',[...new Set(t)].join('\n')+'\n')}
```

MAKEFUN_OUTPUT_DIR=out python3 main.py

MIT License

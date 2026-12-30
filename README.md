# bloodvitals 🩸

A Vitals-style resource monitor written in [Blood](https://github.com/anomalyco/blood):
CPU, memory, temperature, fan, battery and network, read straight from
`/proc` and `/sys` once a second and drawn as terminal panels with gauges
and sparklines. Inspired by [corecoding/Vitals](https://github.com/corecoding/Vitals)
(the GNOME extension) and [orhun/batatui](https://github.com/orhun/batatui)
(the Ratatui port for Blood) — the dashboard is drawn with real batatui
widgets (Block / Gauge / LineGauge / Sparkline / Paragraph), pinned as a
workspace sibling (see Run).

## Run

The dashboard depends on [orhun/batatui](https://github.com/orhun/batatui),
which Blood resolves as a workspace sibling (a fetched copy is refused
because batatui's own gallery `main` provides `std.sys.Host`). Clone both
side by side and drop a workspace file next to them:

```sh
git clone https://github.com/orhun/batatui
echo 'Workspace { members: ["bloodvitals", "batatui"] }' > workspace.blood
cd bloodvitals
```

```sh
blood run                     # live dashboard, Ctrl-C quits
blood run -- --once           # one plain snapshot
blood run -- --fake           # deterministic demo, no hardware
blood run -- --no-ui          # plain text per tick
blood run -- --interval 2 --ticks 30
```

## How it works

Everything that touches the machine lives behind a `Sensors` service:
`Sensors.Live` reads the real `/proc/stat`, `/proc/meminfo`, hwmon
temperature/fan, `/sys/class/power_supply` battery and `/proc/net/dev`
(busiest real interface; loopback/docker/tailscale never count).
`Sensors.Fake` returns deterministic counters that advance with the tick,
so `--fake` animates the exact same dashboard offline. Parsing and math
are pure functions over file text, tested with plain strings.

CPU% and network rates are deltas between two reads, never since-boot
averages — `--once` takes two reads half a second apart for that reason.

## Caveats

Blood is pre-alpha; this is a learning project, not a production monitor.
Temperature is the coretemp package sensor when present, otherwise the
first hwmon temperature that is not the battery.

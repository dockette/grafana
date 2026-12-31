<h1 align=center>Dockette / Grafana</h1>

<p align=center>
   <a href="https://grafana.com/oss/grafana/">Grafana</a> with plugins installed into the image.
</p>

<p align=center>
🕹 <a href="https://f3l1x.io">f3l1x.io</a> | 💻 <a href="https://github.com/f3l1x">f3l1x</a> | 🐦 <a href="https://twitter.com/xf3l1x">@xf3l1x</a>
</p>

<p align=center>
   <a href="https://github.com/dockette/grafana/actions"><img src="https://github.com/dockette/grafana/actions/workflows/docker.yml/badge.svg" alt="GitHub Actions"></a>
   <a href="https://hub.docker.com/r/dockette/grafana"><img src="https://img.shields.io/docker/pulls/dockette/grafana.svg" alt="Docker Hub pulls"></a>
   <a href="https://github.com/sponsors/f3l1x"><img src="https://img.shields.io/badge/sponsor-GitHub%20Sponsors-ea4aaa" alt="GitHub Sponsors"></a>
   <a href="https://github.com/orgs/dockette/discussions"><img src="https://img.shields.io/badge/support-discussions-6f42c1" alt="Support/Discussions"></a>
</p>

-----

The upstream `grafana/grafana` image downloads plugins from grafana.com when it starts (`GF_PLUGINS_PREINSTALL`). This
image installs them at build time. Each plugin has a pinned version.

## Features

- Grafana `13.4.1` on the upstream `grafana/grafana` image
- 22 plugins installed at build time, see the table below
- `GF_PATHS_PLUGINS=/opt/grafana/plugins`: the plugins stay available when you mount a volume on `/var/lib/grafana`
- `GF_PLUGINS_PREINSTALL_DISABLED=true`: no plugin downloads at start
- No requests to external Grafana servers or Gravatar, see [Configuration](#configuration)

| Plugin | Version |
|--------|---------|
| [alexanderzobnin-zabbix-app](https://grafana.com/grafana/plugins/alexanderzobnin-zabbix-app/) | 6.13.0 |
| [briangann-datatable-panel](https://grafana.com/grafana/plugins/briangann-datatable-panel/) | 2.0.2 |
| [briangann-gauge-panel](https://grafana.com/grafana/plugins/briangann-gauge-panel/) | 2.2.0 |
| [camptocamp-prometheus-alertmanager-datasource](https://grafana.com/grafana/plugins/camptocamp-prometheus-alertmanager-datasource/) | 2.3.1 |
| [grafana-clickhouse-datasource](https://grafana.com/grafana/plugins/grafana-clickhouse-datasource/) | 4.26.0 |
| [grafana-clock-panel](https://grafana.com/grafana/plugins/grafana-clock-panel/) | 3.2.5 |
| [grafana-exploretraces-app](https://grafana.com/grafana/plugins/grafana-exploretraces-app/) | 3.2.1 |
| [grafana-lokiexplore-app](https://grafana.com/grafana/plugins/grafana-lokiexplore-app/) | 3.4.0 |
| [grafana-metricsdrilldown-app](https://grafana.com/grafana/plugins/grafana-metricsdrilldown-app/) | 3.4.0 |
| [grafana-polystat-panel](https://grafana.com/grafana/plugins/grafana-polystat-panel/) | 2.1.16 |
| [grafana-pyroscope-app](https://grafana.com/grafana/plugins/grafana-pyroscope-app/) | 3.2.2 |
| [jdbranham-diagram-panel](https://grafana.com/grafana/plugins/jdbranham-diagram-panel/) | 1.10.4 |
| [marcusolsson-csv-datasource](https://grafana.com/grafana/plugins/marcusolsson-csv-datasource/) | 1.0.8 |
| [marcusolsson-json-datasource](https://grafana.com/grafana/plugins/marcusolsson-json-datasource/) | 1.4.6 |
| [marcusolsson-static-datasource](https://grafana.com/grafana/plugins/marcusolsson-static-datasource/) | 6.1.2 |
| [marcusolsson-treemap-panel](https://grafana.com/grafana/plugins/marcusolsson-treemap-panel/) | 2.1.1 |
| [redis-datasource](https://grafana.com/grafana/plugins/redis-datasource/) | 2.2.0 |
| [simpod-json-datasource](https://grafana.com/grafana/plugins/simpod-json-datasource/) | 0.6.7 |
| [vertamedia-clickhouse-datasource](https://grafana.com/grafana/plugins/vertamedia-clickhouse-datasource/) | 3.6.0 |
| [victoriametrics-logs-datasource](https://grafana.com/grafana/plugins/victoriametrics-logs-datasource/) | 0.36.1 |
| [vonage-status-panel](https://grafana.com/grafana/plugins/vonage-status-panel/) | 2.0.4 |
| [yesoreyeram-infinity-datasource](https://grafana.com/grafana/plugins/yesoreyeram-infinity-datasource/) | 4.1.9 |

## Usage

```sh
docker run -d --name grafana -p 3000:3000 dockette/grafana:13.4.1

# Open http://localhost:3000 and log in as admin / admin
```

## Configuration

The image sets these variables. Grafana then works without internet access.

| Variable | Value | Effect | Upstream default |
|----------|-------|--------|------------------|
| `GF_ANALYTICS_REPORTING_ENABLED` | `false` | No usage reporting | `true` |
| `GF_ANALYTICS_CHECK_FOR_UPDATES` | `false` | No check for new Grafana versions | `true` |
| `GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES` | `false` | No check for new plugin versions | `true` |
| `GF_NEWS_NEWS_FEED_ENABLED` | `false` | No news feed | `true` |
| `GF_SECURITY_DISABLE_GRAVATAR` | `true` | No avatars from Gravatar | `false` |
| `GF_GRAFANA_COM_URL` | `http://127.0.0.1:9` | No requests to grafana.com | `https://grafana.com` |
| `GF_GRAFANA_COM_API_URL` | `http://127.0.0.1:9/api` | No requests to the grafana.com API | `https://grafana.com/api` |
| `GF_PLUGINS_PLUGIN_ADMIN_ENABLED` | `false` | No plugin install or update in the UI | `true` |
| `GF_PLUGINS_PUBLIC_KEY_RETRIEVAL_DISABLED` | `true` | No download of the plugin signature key | `false` |
| `GF_SNAPSHOTS_EXTERNAL_ENABLED` | `false` | No publishing of snapshots to raintank.io | `true` |
| `GF_PLUGINS_PREINSTALL_DISABLED` | `true` | No plugin downloads at start | `false` |

To change a value, set the variable when you start the container. For example, to import dashboards from grafana.com by
ID:

```sh
docker run -d -p 3000:3000 \
  -e GF_GRAFANA_COM_URL=https://grafana.com \
  -e GF_GRAFANA_COM_API_URL=https://grafana.com/api \
  dockette/grafana:13.4.1
```

Do not set `GF_PATHS_PLUGINS` to a different path. If you do, Grafana does not find the plugins.

## Versions

| Version | Release |
|---------|---------|
| `dockette/grafana:13.4.1-YYYY.MM.DD` | release `YYYY.MM.DD` |
| `dockette/grafana:13.4.1` | latest release |
| `dockette/grafana:YYYY.MM.DD` | release `YYYY.MM.DD` |
| `dockette/grafana:latest` | latest build of `master` |

All versions build on `grafana/grafana:13.4.1`. Releases are listed on [GitHub](https://github.com/dockette/grafana/releases).

## Development

```sh
make build          # build the image
make test           # list the installed plugins
make test-docker    # start the image, check that the plugins load
make run            # run Grafana on port 13000
make shell          # open a shell in the image
make push           # build and push linux/amd64 and linux/arm64
make version        # print VERSION
make release        # set today's date in VERSION
```

## Maintenance

See [how to contribute](https://github.com/dockette/.github/blob/master/CONTRIBUTING.md) to this package. Consider to
[support](https://github.com/sponsors/f3l1x) **f3l1x**. Thank you for using this package.

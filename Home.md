# Tutorial: setting up erddap-metrics with Prometheus and Grafana

```
[erddap-metrics]          <-- periodically pull metrics --  [Prometheus]                    <-- query -- [Grafana]
[... other targets ...]   <-- periodically pull metrics /   [gathers and stores metrics]                 [visualize metrics]
```
**>>TODO make this a diagram<<**

## Background: Prometheus and Grafana

### Prometheus

From the docs:

> Prometheus is a monitoring platform that collects metrics from monitored targets by scraping metrics HTTP endpoints on these targets

**Let's break this down:**

> Prometheus is a monitoring platform

Prometheus is a tool for monitoring existing systems. Since it stores a history of metrics, you can see trends over time.
There are existing "plugins" (exporters) that let you monitor just about anything, from a linux server to a Postgres database.
And if it doesn't exist you can write your own--like `erddap-metrics`.

> that collects metrics from monitored targets

Prometheus operates using a *pull* model, not a push model.
In other words, Prometheus periodically polls its targets and collects metrics from those systems.
You can set up these targets, and how often to poll them, in the prom configuration files.

> by scraping metrics HTTP endpoints on these targets

In other words, the Prometheus server doesn't need to know anything about its target except for the HTTP endpoint to hit.
This means the prom server and its targets can exist on completely different networks, run on different OSes, etc -- it doesn't matter so long as it can access the endpoint.

For example, even if your existing systems are running in-house, you could set up your prom and grafana servers (and thus your alerts) in the cloud to increase reliability for your monitoring.

**Why use it?**

* Open source, well-supported, active development, robust ecosystem
* Powerful query language enables rollup metrics like `rate`, `min`, `max`, etc
* Distributed architecture makes it easy to run anywhere

Axiom has been using Prometheus/Grafana to instrument and monitor our systems for a few years now.
At this point we try to instrument every new process with prom metrics so we can track what's going on and add alerts.

### Grafana

**>>TODO what is it? why is it useful?<<**

## Set up erddap-metrics

See the [README](https://github.com/axiom-data-science/erddap-metrics) for instructions.

There is a **working example** running at https://erddap-metrics-example.srv.axds.co/metrics

As you can see, this is a simple text result, with one metric on each line.

Here are some example metrics:

```
# HELP erddap_server_status ERDDAP Server status. [1=UP, 0=DOWN]
# TYPE erddap_server_status gauge
erddap_server_status{region="standards"} 1.0
erddap_server_status{region="sensormap"} 1.0
erddap_server_status{region="aoos"} 1.0
erddap_server_status{region="cencoos"} 1.0
erddap_server_status{region="secoora"} 1.0

# HELP erddap_server_num_datasets Total number of datasets on this server (nTotalDatasets)
# TYPE erddap_server_num_datasets gauge
erddap_server_num_datasets{region="standards"} 4.0
erddap_server_num_datasets{region="sensormap"} 38161.0
erddap_server_num_datasets{region="aoos"} 2739.0
erddap_server_num_datasets{region="cencoos"} 1284.0
erddap_server_num_datasets{region="secoora"} 1612.0
```

And explanation:
```
erddap_server_status{region="standards"} 1.0
^ metric name        ^ metric label(s)   ^ metric value
```

Let's set up Prometheus to scrape this endpoint periodically, and store the results.

## Set up Prometheus

The prom docs are a great resource. In particular, check out:

* [Quickstart](https://prometheus.io/docs/introduction/first_steps/)
* [Installation](https://prometheus.io/docs/prometheus/latest/installation/)
* [Docker instructions](https://prometheus.io/docs/prometheus/latest/installation/#using-docker)

To set up a sample prom server, first create a `prometheus.yml` config file:

```yaml
---

global:
  # how often to poll targets for metrics
  scrape_interval:     15s

scrape_configs:
  # scrape erddap-metrics
  # notes:
  #   prom will check the /metrics endpoint by default
  #   port 80 is the default http port
  #   so this is equivalent to checking http://erddap-metrics-example.srv.axds.co/metrics
  - job_name: erddap-metrics
    static_configs:
      - targets: ['erddap-metrics-example.srv.axds.co:80']
```

Then run with:
```
docker run \
    -p 9090:9090 \
    -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
    prom/prometheus
```

Then you can go to http://localhost:9090 to see the running server.

There is a **working example** running at https://erddap-metrics-prom-example.srv.axds.co/

**>>TODO add screenshot<<**

## Set up Grafana

**>>TODO: link to docs<<**

**>>TODO add example running in docker<<**

## More Resources

Prometheus has a [robust ecosystem of third-party exporters that allow you to instrument existing systems](https://prometheus.io/docs/instrumenting/exporters/).
Chances are, if you are using it, someone has written an exporter for it.

In particular, we recommend looking at:

* [node_exporter](https://prometheus.io/docs/guides/node-exporter/)
  * allows you to monitor the status of a linux host (memory usage, CPU, etc)
  * if you have access to the server running ERDDAP, you can set this up to see resource usage
* [blackbox_exporter](https://github.com/prometheus/blackbox_exporter)
  * you can set it up to monitor a set of urls. can probe HTTP, HTTPS, DNS, TCP and ICMP
  * provides metrics like: url up/down, request time, etc
  * you could use this to monitor user-facing websites, APIs, etc -- and ERDDAP too of course

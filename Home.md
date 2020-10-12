# Tutorial: setting up erddap-metrics with Prometheus and Grafana

prom:
  what is it? why is it useful?

grafana 
  what is it? why is it useful?

both are very well supported and under very active development
axiom has been using them for a few years - at this point we try to instrument every new process with prom metrics so we can track what's going on and add alerts



trying it out:

prometheus
 TODO what is prom?
 how to set up: https://prometheus.io/docs/introduction/first_steps/

set up grafana


other out-of-the-box metrics libraries to try: 
 node_exporter - monitor your server cpu, memory, etc - https://prometheus.io/docs/guides/node-exporter/
 blackbox_exporter - poll a url and check up/down, request time, etc - https://github.com/prometheus/blackbox_exporter


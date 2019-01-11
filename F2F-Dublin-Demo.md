A very short demo of tng-bench.

### Workflow

On `tango1` under the user `tngbench` start:
```sh
# 1. clear containers
docker ps

# 2. one terminal:
sudo watch docker ps

# 3. other terminal:
sudo tng-bench-emusrv
```


On `rdev2` do:
```
source venv_tango_sdk/bin/activate

cd vnf-bench-model/experiments/upb-vnf-bench-01/
tng-bench -h
tng-bench -p ped_suricata_experiment_small.yml

tree results
```

Full results:

* [EC Metrics](https://github.com/mpeuster/vnf-bench-model/blob/dev/experiments/upb-vnf-bench-01/experiment-results/result_ec_metrics.csv)
* [TS Metrics](https://github.com/mpeuster/vnf-bench-model/blob/dev/experiments/upb-vnf-bench-01/experiment-results/result_ts_metrics.csv)


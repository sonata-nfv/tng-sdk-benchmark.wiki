The `tng-sdk-benchmark` tool requires a complex setup as described in [this](https://github.com/sonata-nfv/tng-sdk-benchmark/wiki/Setup-execution-platform-(vim-emu)) wiki page. Still, both tools are under heavy developments and thus should be updated regularly to the latest code base. This page describes this process, without the need of full re-installations.

## Assumptions
Installation done like described [here](https://github.com/sonata-nfv/tng-sdk-benchmark/wiki/Setup-execution-platform-(vim-emu)).

## Update procedures

### Machine 1 (controller, running tng-sdk-benchmark)

Connect to machine 1.


```sh
# activate virtual environment in which tng-sdk-benchmark was installed
source venv/bin/activate
```

```sh
# update tng-sdk-benchmark:
# switch to the cloned repository
cd tng-sdk-benchmark/
# get latest master
git pull
# install update
python setup.py develop
cd ..
```

```sh
# update tng-sdk-package:
cd tng-sdk-package/
git pull
python setup.py develop
cd ..
```

```sh
# update tng-sdk-validation:
cd tng-sdk-validation/
git pull
python setup.py develop
cd ..
```

```sh
# update tng-sdk-project:
cd tng-sdk-project/
git pull
python setup.py develop
cd ..
```

### Machine 2 (executor, running vim-emu)

Connect to machine 2 as user `tngbench`.
Stop `tng-sdk-emusrv`.


```sh
# --- update Containernet:
cd containernet/
git pull
sudo python setup.py develop
cd ..
# --- update vim-emu:
cd vim-emu/
git pull
sudo python setup.py develop
cd ..
# --- update tng-bench-emusrv:
cd tng-sdk-benchmark/
sudo python setup.py develop
cd ..
```
Restart `tng-sdk-emusrv` (best in a screen session to keep it running when you disconnect):

```sh
sudo tng-bench-emusrv
```
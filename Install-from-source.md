1. Clone repository
```shell
$ git clone https://github.com/JeiKeiLim/kindle.git
$ cd kindle
```

2. Create conda environment (highly recommended)
```shell
$ conda create -n kindle python=3.8
```

3. Install requirements
```shell
$ ./run_check.sh init
```

4. Build wheel package
```shell
$ ./run_check.sh build
```

5. Install wheel package
```shell
$ pip install dist/kindle-{version}-py3-none-any.whl
```
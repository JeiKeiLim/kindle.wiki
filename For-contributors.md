# Installation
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


# How to commit
1. Write your code
2. Check formatter
```shell
$ ./run_check.sh format
```
3. Check linter
```shell
$ ./run_check.sh lint
```
4. Check unit test
```shell
$ ./run_check.sh test
```

* pre-commit will be installed when you run `make dev` but we recommend you to run formatter and linter often.

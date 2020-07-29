# Step1: Enable self-hosted runner

- To add a self-hosted runner to a user repository, **you must be the repository owner**

- Open ***settings-Actions*** and click ***Add Runner***

![image-20200722082504183](https://i.loli.net/2020/07/22/viY5ONlqX2k6pMD.png)

- Choose **the right os and arch**

![image-20200722102855633](https://i.loli.net/2020/07/22/sEPkhilIG9zumXe.png)

# Step2: Add self-hosted runner in your own server

- If you want to run workflows that use Docker container actions or service containers, **you must use a Linux machine and Docker must be installed.**
- Configuration **must not run with sudo or root user**
- Use the **repo name and token got from the previous step**

```bash
useradd runner
su runner

mkdir -p /home/runner/actions-runner && cd /home/runner/actions-runner
curl -O -L https://github.com/actions/runner/releases/download/v2.267.1/actions-runner-linux-x64-2.267.1.tar.gz
tar xzf ./actions-runner-linux-x64-2.267.1.tar.gz

# use the repo name and token got from the previous step
./config.sh --url https://github.com/<path/to/repo> --token <token>
./run.sh
```

![image-20200722111011762](https://i.loli.net/2020/07/22/3p1YJXCDRmdqa9G.png)

- To use systemd daemon, **make sure your system has systemd**

```bash
su 
./svc.sh install
./svc.sh start
```

![image-20200722111023680](https://i.loli.net/2020/07/22/X9t8LBYEadWcKSy.png)

- Then you can see the runner is registered successfully

![image-20200722103710416](https://i.loli.net/2020/07/22/IqnYQFOwo4KecV3.png)

# Step3: Modify your workflow files

- replace `runs-on: ubuntu-latest` by `runs-on: self-hosted` of the workflow files

![image-20200722104155548](https://i.loli.net/2020/07/22/ngF8A15xVt2ZUsp.png)




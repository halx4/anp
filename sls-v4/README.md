# anp
Docker image with Aws cli, Node, Python &amp; Serverless v4 framework

https://hub.docker.com/r/halx4/anp

`docker build --progress=plain --no-cache -t halx4/anp:sls4-v6 .`

# releases

## sls3-v6
```
#15 [ 6/13] RUN node --version
#15 0.497 v26.15.0
#15 DONE 0.6s

#16 [ 7/13] RUN npm --version
#16 0.638 12.2.3
#16 DONE 0.7s

#17 [ 8/13] RUN python --version
#17 0.456 Python 3.13.5
#17 DONE 0.6s

#18 [ 9/13] RUN pip --version
#18 0.672 pip 25.1.1 from /usr/lib/python3/dist-packages/pip (python 3.13)
#18 DONE 0.8s

#19 [10/13] RUN aws --version
#19 1.140 aws-cli/2.44.2 Python/3.14.10 Linux/5.4.0-150-generic exe/x86_64.debian.13
#19 DONE 1.3s

#20 [11/13] RUN sls --version
#20 0.790 osls version: 4.11.0
#20 DONE 0.8s

#21 [12/13] RUN yarn --version
#21 0.871 1.22.22
#21 DONE 0.9s

#22 [13/13] RUN pnpm --version
#22 0.516 12.29.0
#22 DONE 0.6s
```

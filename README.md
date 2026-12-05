<!--
    Licensed to the Apache Software Foundation (ASF) under one or more
    contributor license agreements.  See the NOTICE file distributed with
    this work for additional information regarding copyright ownership.
    The ASF licenses this file to You under the Apache License, Version 2.0
    (the "License"); you may not use this file except in compliance with
    the License.  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0
    
    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
-->

# seata-go-samples

This repository contains Go transaction examples for [Apache Seata (incubating)](https://seata.apache.org/). See the [incubation disclaimer](DISCLAIMER).

## How to run samples

1. Start the seata-server service with the docker file under the `dockercompose` directory

   ```shell
   git clone https://github.com/apache/incubator-seata-go-samples.git
   cd incubator-seata-go-samples
   ```

   ```shell
   cd dockercompose
   ```

   ```shell
   docker-compose -f docker-compose.yml up -d seata-server
   ```

2. Start and run a sample, for example let's run a basic distributed transaction sample of AT

   ```shell
   cd ../at/basic
   ```

   ```shell
   go run .
   ```

### Customize mysql connection configurations

The default mysql connection configuration is suitable with dockercompose/docker-compose.yml.

You can also customize it by system environment.

System Env Supported:

1. MYSQL_HOST
2. MYSQL_PORT
3. MYSQL_USERNAME
4. MYSQL_PASSWORD
5. MYSQL_DB

## Test a local change to Seata Go

Clone the samples and the Seata Go repository side by side. From their parent directory, create a temporary workspace with Go 1.25 or later:

```shell
git clone https://github.com/apache/incubator-seata-go.git
# Use the incubator-seata-go-samples checkout from the quick start above.
go work init ./incubator-seata-go ./incubator-seata-go-samples
cd incubator-seata-go-samples
go list -m -f '{{.Path}} {{.Dir}}' seata.apache.org/seata-go/v2
```

The printed directory should be your Seata Go checkout. Select a sample that imports `seata.apache.org/seata-go/v2`, such as `tcc/rocketmq`, and follow its setup instructions. Samples that import the unversioned `seata.apache.org/seata-go` module use v1. To test changes to v1, use a Seata Go checkout that declares that exact module path in its `go.mod`.

The workspace leaves the dependencies in the samples' `go.mod` unchanged. Set `GOWORK=off` when running a command against the published dependencies.

If you prefer a module replacement, run the following in the samples checkout with the workspace disabled. Use the module path declared by the local library. This example targets v2:

```shell
GOWORK=off go mod edit -replace=seata.apache.org/seata-go/v2=../incubator-seata-go
GOWORK=off go list -m -f '{{.Replace.Dir}}' seata.apache.org/seata-go/v2
# After testing, remove the local replacement before submitting your changes.
GOWORK=off go mod edit -dropreplace=seata.apache.org/seata-go/v2
```

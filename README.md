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

### PostgreSQL

For AT mode with PostgreSQL, see [at/postgresql](at/postgresql/README.md).

## How to use go mod replace to test samples for new PR

1. Modify the seata-go dependency version to v0.0.0-incompatible, and remove the version number if it exists in the
   original dependency path.

   ```
   //seata.apache.org/seata-go v1.2.0
   seata.apache.org/seata-go v0.0.0-incompatibl
   ```

2. Find the absolute or relative path to your local code.

   ```
   /Users/mac/Desktop/GO/seata-go
   ../seata-go
   ```

3. Add the replace module to the go.mod file and change it to the local code path.

   ```
   seata.apache.org/seata-go =>  ../seata-go
   ```

4. Synchronization dependencies.

   ```shell
   go mod tidy
   ```

5. Run the sample test code.

## How to use go workspace to test samples for new PR (Recommended)

You can use your local project forked to test new pr that haven't merged into seata.apache.org/seata-go.

1. Make sure your go version is 1.18 or later.

2. Fork and download two projects (seata-go and seata-go-samples), and put them into a same local directory.

For examples:

```text
/Users/xxx/code/github.com/yourid/seata-go
/Users/xxx/code/github.com/yourid/seata-go-samples
```

3. Execute go work init command in projects root directory.

```shell
cd /Users/xxx/code/github.com/yourid
```

```shell
go work init
```

You will find a go.work file in /Users/xxx/code/github.com/yourid.

4. Add seata-go and seata-go-samples into the same go workspace.

```shell
go work use ./seata-go
```

```shell
go work use ./seata-go-samples
```

Now, the content of go.work file is as follows.

```text
go 1.25.0

use (
        ./seata-go
        ./seata-go-samples
)
```

5. Run the sample test code in seata-go-samples.

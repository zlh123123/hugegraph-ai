<!--
Licensed to the Apache Software Foundation (ASF) under one
or more contributor license agreements.  See the NOTICE file
distributed with this work for additional information
regarding copyright ownership.  The ASF licenses this file
to you under the Apache License, Version 2.0 (the
"License"); you may not use this file except in compliance
with the License.  You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an
"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied.  See the License for the
specific language governing permissions and limitations
under the License.
-->

# HugeGraph Integration Test Service

Default image: `hugegraph/hugegraph:latest`

## Environment

```text
HUGEGRAPH_URL=http://127.0.0.1:8080
HUGEGRAPH_GRAPH=hugegraph
HUGEGRAPH_USER=admin
HUGEGRAPH_PASSWORD=admin
HUGEGRAPH_GRAPHSPACE=
HUGEGRAPH_REQUIRED=true|false
```

## Semantics

- If `HUGEGRAPH_REQUIRED=true`, selected integration tests fail when the service is unavailable.
- If `HUGEGRAPH_REQUIRED=false`, local integration tests may skip when no service is present.
- Default unit/contract tests must not require Docker.

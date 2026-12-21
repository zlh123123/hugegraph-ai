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

# HugeGraph AI Test Taxonomy

## Layer A: Unit / Pure Contract

- Markers: `unit` or `contract`.
- No Docker, network, real HugeGraph, real LLM provider, embedding provider, reranker provider, vector DB, or UI service.
- Use fakes, fixtures, monkeypatches, and public APIs.

## Layer B: HugeGraph Server Contract

- Markers: `integration` and `hugegraph`.
- Requires HugeGraph Server, default `hugegraph/hugegraph:latest`.
- If selected with `HUGEGRAPH_REQUIRED=true`, service connection failures fail.
- Must import production code and validate real server behavior.

## Layer C: Core Pipeline Smoke

- Marker: `smoke`; also use `integration` and `hugegraph` when real HugeGraph is required.
- Uses production flow/node/operator code.
- Uses fake LLM and deterministic embeddings/vector fixtures.
- Does not define local replacement pipeline implementations inside tests.

## Layer D: External Provider / Optional E2E

- Markers: `external` and usually `slow`.
- May require real provider credentials or non-HugeGraph services.
- Excluded from default PR gates.

## Required Skip Semantics

Do not silently skip selected Layer B tests. Prefer not selecting integration tests locally.
If `HUGEGRAPH_REQUIRED=true`, unavailable HugeGraph is a failure.

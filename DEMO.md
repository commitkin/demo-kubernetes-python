# Kubernetes Python client change for an Airflow test

[Commitkin](https://www.commitkin.com) replays a library change against an existing downstream test. This independent demo supplies the synchronous Python client for [Airflow’s V1Pod serializer test](https://github.com/apache/airflow/blob/dd113fc35cfbbc62237747048ee3d55f1b9c0ee3/task-sdk/tests/task_sdk/serde/test_serializers.py#L191-L209).

The default branch contains the package from kubernetes-client/python at 137669c03c152a9021db218ebe3d470d5c205715. The proposed change uses the merge of [#2631](https://github.com/kubernetes-client/python/pull/2631), ed9ffd4c3c4bee083c1a585a9559257ea02700eb. Both identify as 36.0.0+snapshot. This comparison isolates the regeneration PR, including helper, packaging and dependency changes. It does not compare released versions.

The original setup.py selects the synchronous packages. The snapshots include those directories, the original base links and their source, packaging inputs, ownership and Apache 2.0 licenses. We added this note and a standalone pyproject.toml to identify the distribution and pin setuptools. The client files are unchanged. Unrelated workflows, generator inputs, docs, examples, async code and external test suites are omitted.

Copyright The Kubernetes Authors. No affiliation or endorsement is implied.

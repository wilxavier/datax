# ScylladDB

- [x] Deploy
- [] CQLSH
- [] Keyspace
- [] Tabelas
- [] Inserir
- [] Select

## Deploy

```bash
docker compose up

docker exet -it scylla-node1 nodetool status


```
## CQLSH

```bash
docker exec -it scylla-node1 cqlsh

```

## Keyspace

```cql
CREATE KEYSPACE pets_db WITH REPLICATION { 'class': 'SimpleStrategy','replication_factor':3};

```

# Cơ Sở Dữ Liệu Phân Tán (Distributed Database)

## 1. Database Phân Tán là gì?

Cơ sở dữ liệu phân tán là hệ thống database được lưu trữ trên nhiều máy tính/node khác nhau, có thể ở các vị trí địa lý khác nhau, nhưng hoạt động như một hệ thống duy nhất.

## 2. Kiến trúc cơ bản

### 2.1. Centralized vs Distributed

```
Centralized Database:
┌──────────┐
│ Client 1 │──┐
└──────────┘  │
┌──────────┐  │    ┌──────────────┐
│ Client 2 │──┼───▶│   Database   │
└──────────┘  │    │   Server     │
┌──────────┐  │    └──────────────┘
│ Client 3 │──┘
└──────────┘

Single point of failure!
Limited scalability

Distributed Database:
┌──────────┐
│ Client 1 │──┐
└──────────┘  │
┌──────────┐  │    ┌────────┐  ┌────────┐
│ Client 2 │──┼───▶│ Node 1 │──│ Node 2 │
└──────────┘  │    └────┬───┘  └───┬────┘
┌──────────┐  │         │          │
│ Client 3 │──┘         └──────────┤
└──────────┘                   ┌───▼────┐
                               │ Node 3 │
                               └────────┘

High availability!
Horizontal scalability
```

### 2.2. Data Distribution Strategies

#### Replication (Sao chép)

```
Master-Slave Replication:
┌─────────┐
│ Master  │ (Write)
└────┬────┘
     │ Replicate
     ├──────┬──────┐
     ▼      ▼      ▼
┌─────┐ ┌─────┐ ┌─────┐
│Slave│ │Slave│ │Slave│ (Read)
└─────┘ └─────┘ └─────┘

✅ Read scalability
✅ High availability
❌ Write bottleneck at master

Multi-Master Replication:
┌─────────┐     ┌─────────┐
│ Master1 │◄───►│ Master2 │
└────┬────┘     └────┬────┘
     │               │
     └───────┬───────┘
             ▼
        ┌─────────┐
        │ Master3 │
        └─────────┘

✅ Write scalability
✅ No single point of failure
❌ Conflict resolution complexity
```

#### Partitioning/Sharding (Phân mảnh)

```
Horizontal Partitioning (Sharding):
User data sharded by user_id

Shard 1: user_id 0-999
┌──────────────────────┐
│ user_id │ name       │
├─────────┼────────────┤
│ 1       │ Alice      │
│ 500     │ Bob        │
└──────────────────────┘

Shard 2: user_id 1000-1999
┌──────────────────────┐
│ user_id │ name       │
├─────────┼────────────┤
│ 1000    │ Charlie    │
│ 1500    │ David      │
└──────────────────────┘

Shard 3: user_id 2000-2999
┌──────────────────────┐
│ user_id │ name       │
├─────────┼────────────┤
│ 2000    │ Eve        │
│ 2500    │ Frank      │
└──────────────────────┘

✅ Horizontal scalability
✅ Performance improvement
❌ Complex queries across shards
❌ Rebalancing difficulty
```

## 3. CAP Theorem

### 3.1. CAP Theorem Explained

```
Pick TWO of three:

┌─────────────────────────────────┐
│                                 │
│    C: Consistency               │
│    All nodes see same data      │
│                                 │
│           ╱  │  ╲               │
│          ╱   │   ╲              │
│         ╱    │    ╲             │
│        ╱     │     ╲            │
│       ╱      │      ╲           │
│   CA ╱    CP │ AP    ╲ CA       │
│     ╱        │        ╲         │
│                                 │
│    A: Availability              │
│    Every request gets response  │
│                                 │
│    P: Partition Tolerance       │
│    System works despite         │
│    network failures             │
└─────────────────────────────────┘

In reality: P is always needed (networks fail)
So choose between: CP or AP
```

### 3.2. Database Categories

```
CP (Consistency + Partition Tolerance):
├── MongoDB (with strong consistency)
├── HBase
├── Redis (in certain modes)
└── Google Spanner

Sacrifice: Availability (may reject writes during partition)
Use case: Banking, financial transactions

AP (Availability + Partition Tolerance):
├── Cassandra
├── DynamoDB
├── Riak
└── CouchDB

Sacrifice: Consistency (eventual consistency)
Use case: Social media, analytics, caching

CA (Consistency + Availability):
├── Traditional RDBMS (single node)
└── Not realistic in distributed systems
```

## 4. Consistency Models

### 4.1. Strong Consistency

```
Timeline:
Client 1:  Write(X=1) ───────────────┐
                                      │
Client 2:  ─────────────────── Read(X=1)

Client 2 always sees latest value

Examples: Google Spanner, etcd
Use case: Financial systems
```

### 4.2. Eventual Consistency

```
Timeline:
Client 1:  Write(X=1) ────────────────────┐
                                           │
Node 1:    X=1                             │
Node 2:    X=0 ──[sync]──▶ X=1            │
Node 3:    X=0 ──[sync]──▶ X=1            │
                                           │
Client 2:  ─── Read(X=0?) ─── Read(X=1) ──┘
           (might see old)    (eventually consistent)

Examples: DynamoDB, Cassandra
Use case: Social media feeds, product catalogs
```

### 4.3. Causal Consistency

```
If A causes B, all nodes see A before B

Post → Comment (causal relationship)
All users see post before comment

Examples: MongoDB (causal consistency)
```

## 5. Distributed Database Technologies

### 5.1. Cassandra (AP System)

```
Architecture:
┌──────────────────────────────────┐
│     Cassandra Cluster            │
│                                  │
│  Node1   Node2   Node3   Node4  │
│   ◯───────◯───────◯───────◯     │
│   │       │       │       │     │
│   └───────┴───────┴───────┘     │
│        (Ring topology)           │
└──────────────────────────────────┘

Features:
✅ No single point of failure
✅ Linear scalability
✅ Multi-datacenter replication
✅ Tunable consistency
❌ No joins (denormalization needed)
❌ Limited query flexibility
```

**Cassandra Example:**

```python
from cassandra.cluster import Cluster

# Connect
cluster = Cluster(['node1', 'node2', 'node3'])
session = cluster.connect()

# Create keyspace (like database)
session.execute("""
    CREATE KEYSPACE IF NOT EXISTS myapp
    WITH REPLICATION = {
        'class': 'SimpleStrategy',
        'replication_factor': 3
    }
""")

session.set_keyspace('myapp')

# Create table
session.execute("""
    CREATE TABLE IF NOT EXISTS users (
        user_id uuid PRIMARY KEY,
        username text,
        email text,
        created_at timestamp
    )
""")

# Insert (with consistency level)
from cassandra.query import SimpleStatement
stmt = SimpleStatement(
    "INSERT INTO users (user_id, username, email, created_at) VALUES (?, ?, ?, ?)",
    consistency_level=ConsistencyLevel.QUORUM
)
session.execute(stmt, (uuid.uuid4(), 'alice', 'alice@example.com', datetime.now()))

# Query
rows = session.execute("SELECT * FROM users WHERE user_id = ?", [user_id])
for row in rows:
    print(row.username, row.email)
```

**Consistency Levels:**

```
Write Consistency:
├── ANY: At least 1 node (including hinted handoff)
├── ONE: At least 1 replica node
├── QUORUM: Majority of replicas (N/2 + 1)
├── ALL: All replica nodes
└── LOCAL_QUORUM: Quorum in local datacenter

Read Consistency:
├── ONE: Response from 1 replica
├── QUORUM: Majority consensus
└── ALL: All replicas must respond

Tradeoff: Consistency ↔ Latency/Availability
```

### 5.2. MongoDB (CP System with tunable consistency)

```
Replica Set:
┌───────────────────────────────┐
│       MongoDB Replica Set     │
│                               │
│  ┌─────────┐                  │
│  │ Primary │ (Write)          │
│  └────┬────┘                  │
│       │ Replicate             │
│       ├────────┬────────      │
│       ▼        ▼        ▼     │
│  ┌─────┐  ┌─────┐  ┌─────┐   │
│  │Sec 1│  │Sec 2│  │Arb  │   │
│  └─────┘  └─────┘  └─────┘   │
│  (Read)   (Read)   (Vote)     │
└───────────────────────────────┘

Sharding:
Router (mongos) → Config Servers
                     ↓
    ┌────────────────┼────────────────┐
Shard 1         Shard 2         Shard 3
(Replica Set)   (Replica Set)   (Replica Set)
```

**MongoDB Example:**

```javascript
const { MongoClient } = require('mongodb');

// Connect to replica set
const uri = "mongodb://node1,node2,node3/mydb?replicaSet=rs0";
const client = new MongoClient(uri);

async function run() {
    await client.connect();
    const db = client.db('mydb');
    const collection = db.collection('users');

    // Insert with write concern
    await collection.insertOne(
        { name: 'Alice', age: 30 },
        { writeConcern: { w: 'majority', j: true } }
    );
    // w: 'majority' = wait for majority of replicas
    // j: true = wait for journal

    // Read with read preference
    const users = await collection.find().readPref('secondaryPreferred').toArray();
    // secondaryPreferred = read from secondary if available

    // Transaction (multi-document ACID)
    const session = client.startSession();
    try {
        await session.withTransaction(async () => {
            await collection.updateOne({ name: 'Alice' }, { $inc: { age: 1 } }, { session });
            await collection.insertOne({ name: 'Bob', age: 25 }, { session });
        });
    } finally {
        await session.endSession();
    }

    await client.close();
}

run();
```

### 5.3. PostgreSQL with Replication

```sql
-- Streaming Replication Setup

-- Primary server (postgresql.conf):
wal_level = replica
max_wal_senders = 10
wal_keep_size = 100MB

-- pg_hba.conf (allow replication):
host replication replicator 192.168.1.0/24 md5

-- Standby server:
-- Create standby.signal file
-- recovery.conf (or postgresql.conf):
primary_conninfo = 'host=primary port=5432 user=replicator password=xxx'
```

```python
# Connection pooling with read replicas
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.ext.horizontal_shard import ShardedSession

# Master (write)
engine_master = create_engine('postgresql://user:pass@master:5432/db')

# Replicas (read)
engine_replica1 = create_engine('postgresql://user:pass@replica1:5432/db')
engine_replica2 = create_engine('postgresql://user:pass@replica2:5432/db')

# Use master for writes, replicas for reads
Session = sessionmaker(bind=engine_master)
session = Session()

# Write
session.add(User(name='Alice'))
session.commit()  # Goes to master

# Read (manually route to replica)
from sqlalchemy import create_engine
replica_session = sessionmaker(bind=engine_replica1)()
users = replica_session.query(User).all()  # From replica
```

### 5.4. DynamoDB (AWS - AP System)

```
Architecture:
┌─────────────────────────────────────┐
│           DynamoDB                  │
│                                     │
│  Partition 1   Partition 2   ...   │
│  (Hash range)  (Hash range)        │
│  AZ1, AZ2, AZ3 replication         │
└─────────────────────────────────────┘

Features:
✅ Fully managed
✅ Auto-scaling
✅ Single-digit ms latency
✅ Global tables (multi-region)
❌ Query limitations
❌ Cost at scale
```

```python
import boto3
from boto3.dynamodb.conditions import Key

dynamodb = boto3.resource('dynamodb', region_name='us-east-1')
table = dynamodb.Table('Users')

# Put item
table.put_item(
    Item={
        'user_id': '123',
        'username': 'alice',
        'email': 'alice@example.com'
    }
)

# Get item
response = table.get_item(
    Key={'user_id': '123'},
    ConsistentRead=True  # Strong consistency (default: eventual)
)
user = response['Item']

# Query (requires partition key)
response = table.query(
    KeyConditionExpression=Key('user_id').eq('123')
)

# Scan (expensive!)
response = table.scan(
    FilterExpression=Key('username').eq('alice')
)

# Batch operations
with table.batch_writer() as batch:
    for i in range(100):
        batch.put_item(Item={'user_id': str(i), 'data': f'value{i}'})
```

## 6. Distributed Transactions

### 6.1. Two-Phase Commit (2PC)

```
Phase 1: Prepare
Coordinator                Participants
    │                          │
    ├──────► Prepare ─────────►│ Node 1
    ├──────► Prepare ─────────►│ Node 2
    ├──────► Prepare ─────────►│ Node 3
    │                          │
    │◄────── Vote Yes/No ──────┤
    │                          │

Phase 2: Commit/Abort
    │                          │
    ├──────► Commit ──────────►│ All nodes
    │                          │
    │◄────── ACK ──────────────┤

Problems:
❌ Blocking (if coordinator fails)
❌ Not partition tolerant
❌ Performance overhead
```

### 6.2. Saga Pattern (Microservices)

```
Long-running transactions across services

Order Service → Payment Service → Inventory Service

Success:
1. Create Order    [✓]
2. Process Payment [✓]
3. Reserve Item    [✓]
4. Complete Order  [✓]

Failure + Compensation:
1. Create Order       [✓]
2. Process Payment    [✓]
3. Reserve Item       [✗] Failed!
4. Refund Payment     [✓] Compensate
5. Cancel Order       [✓] Compensate

Types:
├── Choreography: Event-driven, no central coordinator
└── Orchestration: Central coordinator manages saga
```

```python
# Saga orchestrator example
class OrderSaga:
    def __init__(self):
        self.steps = []
        self.compensations = []
    
    async def execute(self, order_data):
        try:
            # Step 1: Create order
            order = await order_service.create(order_data)
            self.steps.append(('order', order.id))
            self.compensations.append(lambda: order_service.cancel(order.id))
            
            # Step 2: Process payment
            payment = await payment_service.charge(order.total)
            self.steps.append(('payment', payment.id))
            self.compensations.append(lambda: payment_service.refund(payment.id))
            
            # Step 3: Reserve inventory
            reservation = await inventory_service.reserve(order.items)
            self.steps.append(('inventory', reservation.id))
            self.compensations.append(lambda: inventory_service.release(reservation.id))
            
            # Complete
            await order_service.complete(order.id)
            return order
        
        except Exception as e:
            # Rollback in reverse order
            for compensation in reversed(self.compensations):
                await compensation()
            raise
```

## 7. Sharding Strategies

### 7.1. Hash-based Sharding

```python
def get_shard(user_id, num_shards=4):
    return hash(user_id) % num_shards

# user_id=12345 → hash → shard 2
# user_id=67890 → hash → shard 0

# Pros: Even distribution
# Cons: Hard to query range (e.g., "users 1000-2000")
```

### 7.2. Range-based Sharding

```python
def get_shard_range(user_id):
    if user_id < 10000:
        return 'shard_0'
    elif user_id < 20000:
        return 'shard_1'
    elif user_id < 30000:
        return 'shard_2'
    else:
        return 'shard_3'

# Pros: Easy range queries
# Cons: Uneven distribution (hotspots)
```

### 7.3. Geo-based Sharding

```
Shard by location:
├── shard_us: US users
├── shard_eu: European users
└── shard_asia: Asian users

Pros: Low latency for regional users
Cons: Complexity for cross-region queries
```

## 8. Consistency Patterns

### 8.1. Read-your-writes Consistency

```
Guarantee: User sees their own updates immediately

Implementation:
1. Write to master
2. Mark timestamp
3. Read from master if recent write
4. Otherwise read from replica
```

```python
class SessionManager:
    def __init__(self):
        self.last_write = {}
    
    def write(self, user_id, data):
        # Write to master
        master_db.write(data)
        self.last_write[user_id] = time.time()
    
    def read(self, user_id):
        # If recent write, read from master
        if time.time() - self.last_write.get(user_id, 0) < 5:
            return master_db.read(user_id)
        else:
            return replica_db.read(user_id)
```

### 8.2. Monotonic Reads

```
Guarantee: Never see older data after seeing newer data

Timeline should be:
Read(X=1) → Read(X=2) ✓
Read(X=2) → Read(X=1) ✗ (violation)

Implementation: Stick to same replica for session
```

## 9. Monitoring Distributed Databases

### 9.1. Key Metrics

```
Performance:
├── Latency (p50, p95, p99)
├── Throughput (QPS)
├── Error rate
└── Connection pool usage

Health:
├── Node status (up/down)
├── Replication lag
├── Disk usage
├── CPU/Memory per node
└── Network saturation

Consistency:
├── Conflicted writes
├── Read repair events
└── Anti-entropy operations
```

### 9.2. Monitoring Tools

```python
# Prometheus metrics for PostgreSQL
from prometheus_client import Gauge, Counter
import psycopg2

replication_lag = Gauge('pg_replication_lag_seconds', 'Replication lag in seconds')
query_counter = Counter('pg_queries_total', 'Total queries')

def monitor_replication():
    conn = psycopg2.connect("dbname=postgres")
    cur = conn.cursor()
    cur.execute("""
        SELECT EXTRACT(EPOCH FROM (now() - pg_last_xact_replay_timestamp()))
        FROM pg_stat_replication
    """)
    lag = cur.fetchone()[0]
    replication_lag.set(lag)
```

## 10. Best Practices

### 10.1. Design Principles

```
✅ Do:
├── Design for failure (nodes will fail)
├── Use appropriate consistency level
├── Denormalize when needed
├── Partition data smartly
├── Monitor replication lag
├── Plan for scaling
└── Test failure scenarios

❌ Don't:
├── Assume strong consistency everywhere
├── Ignore network partitions
├── Use distributed transactions for everything
├── Forget about data locality
└── Ignore monitoring
```

### 10.2. Common Patterns

```
1. CQRS (Command Query Responsibility Segregation)
   - Separate write model from read model
   - Write → Master DB
   - Read → Replicas or materialized views

2. Event Sourcing
   - Store events, not state
   - Rebuild state from events
   - Natural audit log

3. Multi-datacenter
   - Active-active vs active-passive
   - Conflict resolution strategies
   - Geographic routing
```

## Tài liệu tham khảo
- Designing Data-Intensive Applications (Martin Kleppmann)
- Database Internals (Alex Petrov)
- Cassandra: The Definitive Guide
- MongoDB: The Definitive Guide
- Google Spanner Paper
- Amazon DynamoDB Paper

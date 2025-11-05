# 🗄️ Database Schema Guide

## 📋 Overview

GigHub uses a flexible database system that supports both SQLite (for smaller servers) and MySQL (for larger networks). This guide covers the complete database structure, relationships, and optimization strategies.

## 🏗️ Database Architecture

### Supported Database Types
- **SQLite**: Default for single-server setups
- **MySQL**: Recommended for multi-server networks
- **PostgreSQL**: Future support planned

### Connection Management
```yaml
database:
  type: sqlite  # or mysql
  connection-pool-size: 10
  query-timeout: 30
```

## 📊 Core Tables

### contracts
Stores all contract information and current status.

```sql
CREATE TABLE contracts (
    id UUID PRIMARY KEY DEFAULT (random_hex(32)),
    creator_id UUID NOT NULL,
    contractor_id UUID NULL,
    type VARCHAR(50) NOT NULL,
    title VARCHAR(200) NOT NULL,
    description TEXT NOT NULL,
    reward DECIMAL(10,2) NOT NULL,
    deadline BIGINT NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'AVAILABLE',
    created_at BIGINT NOT NULL,
    updated_at BIGINT NOT NULL,
    completed_at BIGINT NULL,
    verified_at BIGINT NULL,
    location_world VARCHAR(50) NULL,
    location_x DOUBLE NULL,
    location_y DOUBLE NULL,
    location_z DOUBLE NULL,
    requirements TEXT NULL,
    metadata TEXT NULL
);

-- Indexes for performance
CREATE INDEX idx_contracts_creator ON contracts(creator_id);
CREATE INDEX idx_contracts_contractor ON contracts(contractor_id);
CREATE INDEX idx_contracts_status ON contracts(status);
CREATE INDEX idx_contracts_type ON contracts(type);
CREATE INDEX idx_contracts_created ON contracts(created_at);
```

#### Field Descriptions
- **id**: Unique contract identifier (UUID)
- **creator_id**: Player who created the contract
- **contractor_id**: Player who accepted the contract (NULL if not accepted)
- **type**: Contract type (MINING, BUILDING, COMBAT, etc.)
- **title**: Short contract title
- **description**: Detailed contract requirements
- **reward**: Payment amount for completion
- **deadline**: Deadline timestamp (Unix epoch)
- **status**: Current contract status
- **created_at**: Creation timestamp
- **updated_at**: Last update timestamp
- **completed_at**: Completion timestamp
- **verified_at**: Verification timestamp
- **location_***: Building contract coordinates
- **requirements**: JSON string of specific requirements
- **metadata**: Additional contract data (JSON)

### contract_history
Tracks all contract state changes for audit trail.

```sql
CREATE TABLE contract_history (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    contract_id UUID NOT NULL,
    player_id UUID NOT NULL,
    action VARCHAR(50) NOT NULL,
    old_status VARCHAR(20) NULL,
    new_status VARCHAR(20) NOT NULL,
    timestamp BIGINT NOT NULL,
    details TEXT NULL,
    FOREIGN KEY (contract_id) REFERENCES contracts(id) ON DELETE CASCADE
);

CREATE INDEX idx_history_contract ON contract_history(contract_id);
CREATE INDEX idx_history_player ON contract_history(player_id);
CREATE INDEX idx_history_timestamp ON contract_history(timestamp);
```

#### Action Types
- **CREATED**: Contract was created
- **ACCEPTED**: Contract was accepted by contractor
- **COMPLETED**: Contractor marked contract as complete
- **VERIFIED**: Creator verified completion
- **CANCELLED**: Contract was cancelled
- **EXPIRED**: Contract deadline passed
- **FAILED**: Contract failed for other reasons

### players
Stores player-specific data and statistics.

```sql
CREATE TABLE players (
    player_id UUID PRIMARY KEY,
    username VARCHAR(16) NOT NULL,
    reputation DECIMAL(3,1) NOT NULL DEFAULT 5.0,
    total_contracts_created INT NOT NULL DEFAULT 0,
    total_contracts_completed INT NOT NULL DEFAULT 0,
    total_contracts_failed INT NOT NULL DEFAULT 0,
    total_earned DECIMAL(15,2) NOT NULL DEFAULT 0.00,
    total_spent DECIMAL(15,2) NOT NULL DEFAULT 0.00,
    first_seen BIGINT NOT NULL,
    last_seen BIGINT NOT NULL,
    statistics TEXT NULL,  -- JSON with detailed stats
    settings TEXT NULL     -- JSON with player preferences
);

CREATE INDEX idx_players_username ON players(username);
CREATE INDEX idx_players_reputation ON players(reputation);
CREATE INDEX idx_players_last_seen ON players(last_seen);
```

### escrow_transactions
Manages payment transactions and escrow operations.

```sql
CREATE TABLE escrow_transactions (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    contract_id UUID NOT NULL,
    from_player_id UUID NOT NULL,
    to_player_id UUID NULL,
    amount DECIMAL(10,2) NOT NULL,
    fee DECIMAL(10,2) NOT NULL DEFAULT 0.00,
    transaction_type VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    created_at BIGINT NOT NULL,
    processed_at BIGINT NULL,
    external_transaction_id VARCHAR(100) NULL,
    notes TEXT NULL,
    FOREIGN KEY (contract_id) REFERENCES contracts(id) ON DELETE CASCADE
);

CREATE INDEX idx_escrow_contract ON escrow_transactions(contract_id);
CREATE INDEX idx_escrow_from_player ON escrow_transactions(from_player_id);
CREATE INDEX idx_escrow_to_player ON escrow_transactions(to_player_id);
CREATE INDEX idx_escrow_status ON escrow_transactions(status);
```

#### Transaction Types
- **HOLD**: Funds held in escrow
- **RELEASE**: Funds released to contractor
- **REFUND**: Funds refunded to creator
- **FEE**: Service fee deduction
- **BONUS**: Bonus payment
- **PENALTY**: Penalty deduction

### reputation_changes
Tracks all reputation modifications for audit purposes.

```sql
CREATE TABLE reputation_changes (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    player_id UUID NOT NULL,
    contract_id UUID NULL,
    change_type VARCHAR(50) NOT NULL,
    old_value DECIMAL(3,1) NOT NULL,
    new_value DECIMAL(3,1) NOT NULL,
    reason VARCHAR(200) NOT NULL,
    timestamp BIGINT NOT NULL,
    admin_id UUID NULL,  -- NULL for automatic changes
    FOREIGN KEY (player_id) REFERENCES players(player_id) ON DELETE CASCADE,
    FOREIGN KEY (contract_id) REFERENCES contracts(id) ON DELETE SET NULL
);

CREATE INDEX idx_reputation_player ON reputation_changes(player_id);
CREATE INDEX idx_reputation_contract ON reputation_changes(contract_id);
CREATE INDEX idx_reputation_timestamp ON reputation_changes(timestamp);
```

## 🔗 Table Relationships

### Entity Relationship Diagram
```
players (1) ──────── (∞) contracts
  │                      │
  │                      │
  │                      └── (∞) contract_history
  │
  ├── (1) ──────── (∞) reputation_changes
  │
  └── (1) ──────── (∞) escrow_transactions
                      │
                      └── (1) ──────── (∞) contracts
```

### Foreign Key Constraints
- All contract-related tables reference `contracts.id`
- Player-related tables reference `players.player_id`
- Cascading deletes maintain data integrity
- ON DELETE SET NULL for optional relationships

## 📈 Data Types and Constraints

### UUID Handling
```sql
-- MySQL 8.0+ native UUID support
id UUID DEFAULT (random_hex(32))

-- Older MySQL versions
id BINARY(16) NOT NULL

-- SQLite
id TEXT NOT NULL DEFAULT (lower(hex(randomblob(4))) || '-' || lower(hex(randomblob(2))) || '-' || lower(hex(randomblob(2))) || '-' || lower(hex(randomblob(2))) || '-' || lower(hex(randomblob(6))))
```

### Timestamp Storage
```sql
-- Unix epoch timestamps (milliseconds)
created_at BIGINT NOT NULL

-- For human-readable dates (optional)
created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
```

### JSON Data Storage
```sql
-- MySQL 5.7+ JSON support
metadata JSON NULL

-- SQLite TEXT storage
metadata TEXT NULL  -- Store as JSON string
```

## 🔍 Query Examples

### Common Queries

#### Get Player's Active Contracts
```sql
SELECT c.*, p.username as contractor_name
FROM contracts c
LEFT JOIN players p ON c.contractor_id = p.player_id
WHERE c.creator_id = ? AND c.status IN ('AVAILABLE', 'IN_PROGRESS', 'COMPLETED')
ORDER BY c.created_at DESC;
```

#### Get Available Contracts by Type
```sql
SELECT c.*, creator.username as creator_name, creator.reputation as creator_reputation
FROM contracts c
JOIN players creator ON c.creator_id = creator.player_id
WHERE c.status = 'AVAILABLE' AND c.type = ?
ORDER BY c.reward DESC, c.created_at ASC;
```

#### Player Reputation History
```sql
SELECT rc.*, c.title as contract_title
FROM reputation_changes rc
LEFT JOIN contracts c ON rc.contract_id = c.id
WHERE rc.player_id = ?
ORDER BY rc.timestamp DESC
LIMIT 50;
```

#### Financial Summary
```sql
SELECT 
    COUNT(*) as total_contracts,
    SUM(CASE WHEN status = 'VERIFIED' THEN reward ELSE 0 END) as total_spent,
    AVG(CASE WHEN status = 'VERIFIED' THEN reward END) as avg_contract_value
FROM contracts 
WHERE creator_id = ? AND created_at > ?;
```

### Performance Queries

#### Contract Statistics
```sql
-- Optimized for dashboard display
SELECT 
    status,
    COUNT(*) as count,
    SUM(reward) as total_value,
    AVG(reward) as avg_value
FROM contracts
WHERE created_at > ?
GROUP BY status;
```

#### Leaderboard Query
```sql
-- Top contractors by completed contracts
SELECT 
    p.player_id,
    p.username,
    p.reputation,
    p.total_contracts_completed,
    p.total_earned
FROM players p
WHERE p.total_contracts_completed > 0
ORDER BY p.total_earned DESC, p.reputation DESC
LIMIT 10;
```

## 🛠️ Database Optimization

### Indexing Strategy

#### Primary Indexes
```sql
-- Essential for performance
CREATE INDEX idx_contracts_status_type ON contracts(status, type);
CREATE INDEX idx_contracts_creator_status ON contracts(creator_id, status);
CREATE INDEX idx_contracts_deadline ON contracts(deadline) WHERE status = 'AVAILABLE';
```

#### Composite Indexes
```sql
-- For complex queries
CREATE INDEX idx_contracts_search ON contracts(type, status, reward DESC, created_at);
CREATE INDEX idx_players_stats ON players(reputation DESC, total_contracts_completed DESC);
```

#### Partial Indexes (MySQL 8.0+)
```sql
-- Index only active contracts
CREATE INDEX idx_active_contracts ON contracts(created_at) 
WHERE status IN ('AVAILABLE', 'IN_PROGRESS');
```

### Query Optimization

#### Efficient Pagination
```sql
-- Better than OFFSET for large datasets
SELECT * FROM contracts 
WHERE created_at < ? AND status = 'AVAILABLE'
ORDER BY created_at DESC 
LIMIT 20;
```

#### Caching Strategy
```sql
-- Materialized view for statistics
CREATE VIEW contract_stats AS
SELECT 
    DATE(FROM_UNIXTIME(created_at/1000)) as date,
    COUNT(*) as contracts_created,
    SUM(reward) as total_value,
    AVG(reward) as avg_reward
FROM contracts
GROUP BY DATE(FROM_UNIXTIME(created_at/1000));
```

## 🔧 Database Maintenance

### Cleanup Operations

#### Remove Old Data
```sql
-- Archive contracts older than 90 days
DELETE FROM contracts 
WHERE status IN ('VERIFIED', 'CANCELLED', 'EXPIRED') 
AND updated_at < ?;

-- Clean up old history entries
DELETE FROM contract_history 
WHERE timestamp < ?;
```

#### Optimization Commands
```sql
-- SQLite optimization
VACUUM;
ANALYZE;

-- MySQL optimization
OPTIMIZE TABLE contracts, players, escrow_transactions;
ANALYZE TABLE contracts, players, escrow_transactions;
```

### Backup Strategies

#### SQLite Backup
```bash
# Create backup
cp plugins/GigHub/database.db backups/gighub_$(date +%Y%m%d_%H%M%S).db

# Automated backup script
#!/bin/bash
BACKUP_DIR="/path/to/backups"
DB_FILE="/path/to/plugins/GigHub/database.db"
DATE=$(date +%Y%m%d_%H%M%S)

cp "$DB_FILE" "$BACKUP_DIR/gighub_$DATE.db"
find "$BACKUP_DIR" -name "gighub_*.db" -mtime +7 -delete
```

#### MySQL Backup
```bash
# Full backup
mysqldump -u username -p database_name > backup_$(date +%Y%m%d).sql

# Automated backup
#!/bin/bash
BACKUP_DIR="/path/to/backups"
DATE=$(date +%Y%m%d_%H%M%S)

mysqldump -u gighub -p gighub > "$BACKUP_DIR/gighub_$DATE.sql"
find "$BACKUP_DIR" -name "gighub_*.sql" -mtime +7 -delete
```

## 🚀 Migration and Upgrades

### Schema Versioning
```sql
-- Version tracking table
CREATE TABLE schema_version (
    version INT PRIMARY KEY,
    applied_at BIGINT NOT NULL,
    description TEXT NOT NULL
);

INSERT INTO schema_version VALUES (1, UNIX_TIMESTAMP()*1000, 'Initial schema');
```

### Migration Scripts

#### Version 1 to 2
```sql
-- Add new columns
ALTER TABLE contracts ADD COLUMN priority INT DEFAULT 0;
ALTER TABLE players ADD COLUMN settings TEXT NULL;

-- Update version
INSERT INTO schema_version VALUES (2, UNIX_TIMESTAMP()*1000, 'Added priority and settings');
```

### Data Migration
```sql
-- Migrate from old contract system
INSERT INTO contracts (id, creator_id, title, reward, ...)
SELECT 
    UUID(),
    old_creator_id,
    old_title,
    old_reward,
    ...
FROM old_contracts_table;
```

## 🔍 Monitoring and Debugging

### Performance Monitoring
```sql
-- Slow query log
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;

-- Query performance analysis
EXPLAIN SELECT * FROM contracts WHERE status = 'AVAILABLE' AND type = 'MINING';
```

### Data Integrity Checks
```sql
-- Orphaned reputation changes
SELECT rc.* FROM reputation_changes rc
LEFT JOIN players p ON rc.player_id = p.player_id
WHERE p.player_id IS NULL;

-- Invalid contract statuses
SELECT DISTINCT status FROM contracts 
WHERE status NOT IN ('AVAILABLE', 'IN_PROGRESS', 'COMPLETED', 'VERIFIED', 'CANCELLED', 'EXPIRED');
```

### Statistics Queries
```sql
-- Database size analysis
SELECT 
    table_name,
    ROUND(((data_length + index_length) / 1024 / 1024), 2) AS 'Size (MB)'
FROM information_schema.tables 
WHERE table_schema = 'gighub'
ORDER BY (data_length + index_length) DESC;
```

---

**Need API info? Check out the [API Documentation](API-Documentation)!**

# ⚙️ Configuration Guide

## 📁 File Structure

GigHub creates these files in your `plugins/GigHub/` directory:
```
plugins/GigHub/
├── config.yml          # Main configuration
├── database.db         # SQLite database (if using SQLite)
└── lang/
    ├── en_US.yml       # English messages
    ├── ru_RU.yml       # Russian messages
    └── pl_PL.yml       # Polish messages
```

## 🔧 Main Configuration (config.yml)

### Economy Settings
```yaml
economy:
  commission-percentage: 5.0  # % fee taken from each contract
  min-balance: 1000.0        # Minimum balance to create contracts
```

### Database Configuration
```yaml
database:
  type: sqlite              # Database type: sqlite or mysql
  
  # SQLite settings (default)
  sqlite:
    file: database.db       # Database filename
    
  # MySQL settings (for larger servers)
  mysql:
    host: localhost
    port: 3306
    database: gighub
    username: gighub
    password: your_password
    pool-size: 10
```

### Contract Settings
```yaml
contracts:
  max-active-per-player: 10     # Maximum contracts per player
  default-deadline-days: 7      # Default contract deadline
  min-reward: 100.0            # Minimum reward amount
  max-reward: 100000.0         # Maximum reward amount
  
  # Contract type settings
  mining:
    enabled: true
    max-quantity: 10000        # Max items for mining contracts
    
  building:
    enabled: true
    max-size: 1000            # Max area for building contracts
    
  combat:
    enabled: true
    min-mobs: 1               # Minimum mobs to kill
    
  farming:
    enabled: true
    max-crops: 5000           # Max crops for farming contracts
```

### GUI Settings
```yaml
gui:
  refresh-interval: 30        # GUI update interval (seconds)
  auto-close-inactive: 300    # Auto-close GUI after inactivity (seconds)
  
  # GUI sizes
  contract-creation-size: 54  # Size of contract creation GUI
  contract-list-size: 54      # Size of contract list GUI
```

### Reputation System
```yaml
reputation:
  enabled: true
  starting-reputation: 5.0    # New player reputation (0-10)
  min-reputation: 0.0         # Minimum possible reputation
  max-reputation: 10.0        # Maximum possible reputation
  
  # Reputation changes
  completion-bonus: 0.1       # Reputation gain for completion
  failure-penalty: 0.5        # Reputation loss for failure
  cancellation-penalty: 0.2   # Reputation loss for cancellation
```

### Escrow Settings
```yaml
escrow:
  enabled: true
  auto-verify-timeout: 7      # Days until auto-verification
  dispute-timeout: 3          # Days to resolve disputes
  
  # Escrow fees
  fee-percentage: 2.0         # Escrow service fee
  min-fee: 10.0              # Minimum escrow fee
```

## 🌍 Localization

### Message Files
Edit `plugins/GigHub/lang/en_US.yml` to customize messages:

```yaml
prefix: "&8[&6GigHub&8]"  # Plugin prefix

# GUI Messages
gui:
  contract-creation:
    title: "&6Contract Creation"
    select-type: "&eSelect contract type"
    enter-title: "&7Enter contract title in chat:"
    # ... more messages
```

### Supported Languages
- **en_US** - English (default)
- **ru_RU** - Russian  
- **pl_PL** - Polish

### Adding Custom Language
1. Copy `en_US.yml` to `your_locale.yml`
2. Translate all messages
3. Set in `config.yml`:
```yaml
locale:
  default: your_locale
```

## 🔍 Advanced Configuration

### Performance Tuning
```yaml
performance:
  # Database settings
  connection-pool-size: 10     # Database connections
  query-timeout: 30            # Query timeout (seconds)
  
  # Cache settings
  cache-size: 1000            # Contract cache size
  cache-ttl: 300              # Cache TTL (seconds)
  
  # Async settings
  async-operations: true      # Use async operations
  max-async-tasks: 5          # Maximum async tasks
```

### Security Settings
```yaml
security:
  # Anti-exploit
  max-contracts-per-hour: 10   # Rate limiting
  max-reward-per-day: 50000   # Daily reward limit
  
  # Validation
  validate-contracts: true     # Enable contract validation
  strict-mode: false          # Strict validation mode
```

### Integration Settings
```yaml
integrations:
  # PlaceholderAPI
  placeholderapi:
    enabled: true
    
  # WorldGuard
  worldguard:
    enabled: true
    allow-building-in-regions: true
    
  # Lands
  lands:
    enabled: true
    respect-claims: true
```

## 🔄 Reloading Configuration

### In-Game Reload
```
/gigadmin reload
```

### Console Reload
```
gigadmin reload
```

### Manual Reload
1. Edit configuration files
2. Run reload command
3. Check console for errors

## 🚨 Troubleshooting

### Common Config Issues

**"Invalid configuration"**
- Check YAML syntax (use [YAML Lint](https://yaml-online-parser.appspot.com/))
- Ensure proper indentation
- Verify all required sections exist

**"Database connection failed"**
- Verify database settings
- Check MySQL credentials
- Ensure database exists

**"Permission denied"**
- Check file permissions
- Ensure plugin can write to its directory
- Verify database file permissions

### Debug Mode
Enable debug logging:
```yaml
debug:
  enabled: true
  verbose: false  # Set to true for detailed logs
```

### Reset Configuration
To reset to defaults:
1. Stop server
2. Delete `config.yml`
3. Start server (will regenerate)

## 📊 Performance Monitoring

### Monitoring Commands
```
/gigadmin stats    # Server statistics
/gigadmin testdata # Create test contracts
```

### Database Optimization
```yaml
database:
  # Optimization settings
  optimize-on-startup: true
  vacuum-interval: 24  # Hours between SQLite vacuum
```

---

**Need more help? Check out the [Permissions Guide](Permissions)!**

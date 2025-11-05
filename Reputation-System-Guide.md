# 🏆 Reputation System Guide

## 📋 Overview

The GigHub reputation system helps build trust between players by tracking their reliability and success rate in completing contracts. A good reputation leads to better opportunities and higher earning potential.

## ⭐ How Reputation Works

### Reputation Score
- **Range**: 0.0 (worst) to 10.0 (best)
- **Starting Score**: 5.0/10 for new players
- **Decimal Precision**: Scores show one decimal place (e.g., 4.7, 5.2)
- **Public Information**: Anyone can check a player's reputation

### Score Components
Reputation is calculated based on:
- **Completion Rate**: Percentage of contracts successfully completed
- **Success History**: Recent contract performance
- **Reliability**: Consistency in meeting deadlines
- **Quality Factors**: Contract creator ratings (future feature)

## 📈 Reputation Changes

### Positive Changes

#### Successful Contract Completion
- **Base Gain**: +0.1 reputation points
- **Bonus Factors**:
  - Early completion: +0.05 extra
  - High-value contracts: +0.02 extra
  - Perfect completion streak: +0.03 extra
- **Maximum Gain**: +0.2 per contract

#### Consistency Bonus
- **5+ Completions in Row**: +0.1 bonus
- **10+ Completions in Row**: +0.2 bonus
- **Perfect Week (7 days)**: +0.15 bonus

### Negative Changes

#### Failed Contracts
- **Base Penalty**: -0.5 reputation points
- **Aggravating Factors**:
  - Abandoned contracts: -0.7 extra
  - Multiple failures: -0.1 extra per failure
- **Maximum Penalty**: -1.0 per incident

#### Contract Cancellation
- **Creator Cancellation**: -0.2 reputation points
- **Contractor Cancellation**: -0.3 reputation points
- **Last-Minute Cancellation**: -0.4 extra

#### Deadline Misses
- **Late Completion**: -0.1 reputation points
- **Very Late (50%+ overtime)**: -0.3 reputation points
- **Expired Contract**: -0.5 reputation points

## 🔍 Checking Reputation

### In-Game Commands
```
/gig reputation              # Check your own reputation
/gig reputation PlayerName    # Check another player's reputation
```

### Reputation Display Format
```
⭐ Reputation: 7.3/10.0
📊 Success Rate: 85%
✅ Completed: 42 contracts
❌ Failed: 3 contracts
🏅 Status: Reliable Contractor
```

### Reputation Tiers
- **0.0 - 2.0**: ⚠️ Unreliable
- **2.1 - 4.0**: 🔶 New/Learning
- **4.1 - 6.0**: ✅ Average
- **6.1 - 8.0**: 🌟 Reliable
- **8.1 - 9.5**: 💎 Excellent
- **9.6 - 10.0**: 👑 Legendary

## 🎯 Reputation Benefits

### For Contractors

#### Higher Value Contracts
- **Reputation 6.0+**: Access to contracts over $5000
- **Reputation 8.0+**: Access to contracts over $10000
- **Reputation 9.0+**: Priority for premium contracts

#### Better Opportunities
- **High Reputation Players** get priority in contract listings
- **Exclusive Contracts** available only to reputable players
- **Higher Success Rate** in contract applications

#### Trust Building
- **Instant Acceptance**: Some creators auto-accept high-reputation players
- **Reduced Requirements**: Less strict verification for trusted players
- **Better Terms**: Negotiable rewards and deadlines

### For Contract Creators

#### Quality Contractors
- **Attract Better Players**: High-reputation creators attract serious contractors
- **Faster Completion**: Reputable creators get quicker responses
- **Reliable Service**: Lower risk of contract abandonment

#### Reputation Display
- **Creator Reputation**: Shows in contract listings
- **Trust Indicators**: Players prefer working with reputable creators
- **Market Advantage**: Better reputation = more contract views

## 📊 Reputation Statistics

### Personal Stats
```
📈 Your Reputation History:
├── Current: 7.3/10.0
├── This Week: +0.4
├── This Month: +1.2
├── Best Streak: 15 completions
└── Total Contracts: 45
```

### Server Leaderboards
```
🏆 Top Contractors This Week:
1. BuilderSteve - 9.2/10.0 (12 contracts)
2. MinerAlex - 8.8/10.0 (10 contracts)
3. FighterMax - 8.5/10.0 (8 contracts)
```

### Performance Metrics
- **Completion Rate**: Percentage of accepted contracts completed
- **Average Rating**: Based on contract creator feedback
- **Reliability Score**: Consistency in meeting deadlines
- **Experience Points**: Total contracts completed

## 🛠️ Building Good Reputation

### Starting Out
1. **Take Small Contracts**: Build experience with easier tasks
2. **Be Realistic**: Accept contracts you can actually complete
3. **Communicate Well**: Keep contract creators informed
4. **Meet Deadlines**: Complete work on time, every time

### Advanced Strategies
1. **Specialize**: Focus on specific contract types
2. **Quality Work**: Go beyond minimum requirements
3. **Build Relationships**: Work regularly with the same creators
4. **Maintain Consistency**: Avoid long gaps between contracts

### Avoiding Reputation Damage
1. **Don't Overcommit**: Only accept contracts you can handle
2. **Communicate Issues**: Report problems early
3. **Cancel Professionally**: If you must cancel, do it respectfully
4. **Learn from Mistakes**: Improve after failed contracts

## 🔄 Reputation Recovery

### Recovering from Low Reputation
1. **Start Small**: Take easy, low-risk contracts
2. **Be Consistent**: Maintain steady completion rate
3. **Extra Effort**: Over-deliver on requirements
4. **Time Investment**: Reputation improves gradually over time

### Recovery Speed
- **Slow Recovery (0.1-0.3 per week)**: Normal improvement rate
- **Moderate Recovery (0.4-0.6 per week)**: Consistent high-quality work
- **Fast Recovery (0.7+ per week)**: Exceptional performance streak

### Recovery Strategies
- **Bulk Contracts**: Complete multiple similar contracts
- **High-Value Work**: Take on challenging, high-reward contracts
- **Perfect Streaks**: Maintain unbroken completion records
- **Community Service**: Help new players (future feature)

## 🚨 Reputation Penalties

### Automatic Penalties
- **Contract Abandonment**: -0.7 reputation
- **Multiple Failures**: Additional -0.1 per failure
- **Deadline Expiration**: -0.5 reputation
- **Player Reports**: -0.2 to -1.0 (verified reports only)

### Manual Adjustments
- **Admin Intervention**: Server admins can adjust reputation
- **Appeal Process**: Players can appeal reputation changes
- **Reset Option**: Complete reputation reset (rare cases)

### Protection Systems
- **New Player Protection**: Less severe penalties for first 5 contracts
- **Grace Period**: 24-hour grace period for minor issues
- **Appeal Window**: 7 days to contest reputation changes

## 📈 Advanced Features

### Reputation Badges
- **🥉 Bronze**: 50+ completed contracts, 7.0+ reputation
- **🥈 Silver**: 100+ completed contracts, 8.0+ reputation
- **🥇 Gold**: 200+ completed contracts, 9.0+ reputation
- **💎 Diamond**: 500+ completed contracts, 9.5+ reputation

### Special Titles
- **⭐ Rising Star**: Fastest reputation improvement
- **🛡️ Reliable**: 95%+ completion rate
- **⚡ Speed Demon**: Always completes early
- **🎯 Perfect Record**: Zero failed contracts

### Future Features
- **Contract Creator Ratings**: Rate your contractors
- **Skill Badges**: Specialization recognition
- **Guild Reputation**: Team-based reputation (future)
- **Cross-Server Reputation**: Global reputation system

## 🔧 Configuration

### Server Settings
```yaml
reputation:
  starting-score: 5.0
  min-score: 0.0
  max-score: 10.0
  
  # Reputation changes
  completion-bonus: 0.1
  failure-penalty: 0.5
  cancellation-penalty: 0.2
  
  # Protection
  new-player-protection: true
  grace-period-days: 7
```

### Customization Options
- **Score Multipliers**: Adjust for server economy
- **Protection Periods**: New player protection duration
- **Decay Settings**: Reputation decay over time (optional)
- **Bonus Categories**: Custom reputation bonuses

---

**Need contract info? Check out the [Contract Types Guide](Contract-Types)!**

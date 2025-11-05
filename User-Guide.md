# 🎮 User Guide

## 🚀 Getting Started

Welcome to GigHub! This guide will help you understand how to use the contract system as a player.

### What is GigHub?
GigHub is a contract marketplace where you can:
- **Create jobs** for other players to complete
- **Accept work** from other players
- **Get paid securely** through an escrow system
- **Build reputation** through successful completions

## 🎯 First Steps

### 1. Open the Main Menu
```
/gig
```
This opens the main GigHub GUI where you can:
- Browse available contracts
- Create new contracts
- View your active contracts
- Check your reputation

### 2. Check Your Balance
Make sure you have enough money to create contracts or pay for services:
```
/money
```

### 3. View Available Contracts
Click "Browse Contracts" or use:
```
/gig list
```

## 📝 Creating Contracts

### Step 1: Open Creation GUI
```
/gig create
```

### Step 2: Choose Contract Type
Available contract types:
- **⛏️ Mining** - Pay players to gather resources
- **🏗️ Building** - Pay players to build structures
- **⚔️ Combat** - Pay players to fight mobs/players
- **🌾 Farming** - Pay players to harvest crops
- **📦 Item Request** - Pay players to deliver items
- **🎯 Custom** - Create your own task type

### Step 3: Fill Contract Details
For each contract type, you'll need to provide:

#### Mining Contracts
- **Title**: Clear description of what to mine
- **Description**: Details about location, requirements
- **Reward**: Amount to pay the miner
- **Deadline**: How long the contract is active
- **Items**: What resources to gather (diamonds, iron, etc.)

#### Building Contracts
- **Title**: What needs to be built
- **Description**: Building specifications, location
- **Reward**: Payment for construction
- **Deadline**: Time limit for completion
- **Location**: Click to set building location

#### Combat Contracts
- **Title**: What enemies to defeat
- **Description**: Location, difficulty, special rules
- **Reward**: Payment for combat service
- **Deadline**: Time limit for completion

#### Farming Contracts
- **Title**: What crops to harvest
- **Description**: Farm location, crop types
- **Reward**: Payment for harvesting
- **Deadline**: Time limit for completion

#### Item Request Contracts
- **Title**: What items you need
- **Description**: Item specifications, quality
- **Reward**: Payment for items
- **Deadline**: Delivery time limit

### Step 4: Set Reward
- **Minimum**: Server minimum (usually $100)
- **Maximum**: Server maximum (usually $100,000)
- **Escrow Fee**: Small percentage held for security

### Step 5: Submit Contract
Review all details and click "Submit Contract". Your money will be held in escrow until the work is completed.

## 🔍 Finding and Accepting Contracts

### Browse Available Contracts
1. Open main menu: `/gig`
2. Click "Browse Contracts"
3. Browse through available jobs
4. Click on any contract to see details

### Contract Information
Each contract shows:
- **📋 Title & Description** - What needs to be done
- **💰 Reward** - How much you'll earn
- **⏰ Deadline** - Time limit for completion
- **👤 Creator** - Who posted the contract
- **⭐ Reputation** - Creator's reputation score

### Accept a Contract
1. Find a contract you want to do
2. Click "Accept Contract"
3. The contract is now yours to complete!

## ✅ Completing Contracts

### Track Your Contracts
```
/gig my
```
This shows:
- **Contracts to Complete** (as contractor)
- **Your Active Contracts** (as creator)
- **Completed Contracts** (history)

### Mark Work as Complete
1. Finish the contract requirements
2. Use `/gig my` to find your contract
3. Click "Mark as Complete"
4. Wait for the creator to verify your work

### What Happens Next
- **Creator gets notification** to verify completion
- **You receive payment** when they confirm
- **Both players get reputation** changes
- **Contract moves to history**

## 🔧 Managing Your Contracts

### View Contract Details
```
/gig info <contract_id>
```
Shows complete contract information including:
- All requirements and specifications
- Current status and progress
- Time remaining until deadline
- Participant information

### Cancel Your Own Contracts
You can cancel contracts you created (if not yet accepted):
```
/gig cancel <contract_id>
```
- **Refund**: You get most of your money back
- **Reputation**: Small reputation penalty
- **Timing**: Only cancel before someone accepts

### Contract Statuses
- **📋 Available** - Open for anyone to accept
- **🔄 In Progress** - Someone is working on it
- **✅ Completed** - Work done, waiting verification
- **✅ Verified** - Completed and paid
- **❌ Cancelled** - Cancelled by creator
- **⏰ Expired** - Deadline passed

## 🏆 Reputation System

### How Reputation Works
- **Starting Score**: 5.0/10 for new players
- **Range**: 0.0 (worst) to 10.0 (best)
- **Factors**: Completion rate, quality, reliability

### Reputation Changes
- **✅ Successful Completion**: +0.1 reputation
- **❌ Failed Contract**: -0.5 reputation
- **❌ Cancellation**: -0.2 reputation
- **⭐ Consistency**: Bonus for maintaining high completion rate

### Check Reputation
```
/gig reputation          # Your reputation
/gig reputation PlayerName  # Another player's reputation
```

### Reputation Benefits
- **Higher Rewards**: Players with good reputation can charge more
- **More Opportunities**: Players prefer hiring reputable contractors
- **Trust Building**: High reputation shows reliability

## 💰 Payment System

### How Escrow Works
1. **Creator deposits** full reward amount
2. **GigHub holds** money securely in escrow
3. **Contractor completes** the work
4. **Creator verifies** completion
5. **Contractor gets paid** automatically
6. **Service fee** deducted from reward

### Service Fees
- **Commission**: Small percentage (usually 5%)
- **Escrow Fee**: Security fee (usually 2%)
- **Total Fees**: Around 7% of reward amount
- **Minimum Fee**: Small minimum to prevent abuse

### Payment Examples
```
Contract Reward: $1000
- Commission (5%): $50
- Escrow Fee (2%): $20
- Contractor Receives: $930
```

## 🎯 Tips for Success

### For Contract Creators
- **Be Specific**: Clear requirements prevent disputes
- **Set Fair Rewards**: Competitive rates attract better contractors
- **Check Reputation**: Hire players with good track records
- **Verify Promptly**: Quick verification builds your reputation

### For Contractors
- **Start Small**: Build reputation with easier contracts first
- **Communicate**: Ask questions if requirements are unclear
- **Be Reliable**: Complete work on time for better reputation
- **Document**: Take screenshots of completed work

### General Tips
- **Read Carefully**: Understand all requirements before accepting
- **Be Realistic**: Set reasonable deadlines and rewards
- **Build Trust**: Good reputation leads to better opportunities
- **Stay Active**: Regular participation builds your network

## 🚨 Troubleshooting

### Common Issues

**Can't create contract?**
- Check your balance: `/money`
- Verify you have permission: `gighub.create`
- Check server minimums and maximums

**Contract not showing up?**
- Wait a few minutes for GUI to refresh
- Check if contract was approved
- Verify you meet all requirements

**Payment not received?**
- Check if contract was verified by creator
- Wait a few minutes for processing
- Contact admin if issues persist

**Reputation not updating?**
- Reputation updates after contract completion
- Check your contract history
- Allow time for system to update

### Getting Help
- **Admin Commands**: `/gigadmin help` (if you have permissions)
- **Server Staff**: Contact server moderators
- **Bug Reports**: Report issues on GitHub

## 📊 Advanced Features

### Contract Templates
Create templates for frequently posted contracts:
- Save common contract types
- Quick reuse with modifications
- Consistent formatting and requirements

### Bulk Operations
- Accept multiple similar contracts
- Create contracts in batches
- Mass management tools

### Statistics Tracking
- Personal completion rates
- Earnings over time
- Reputation trends
- Popular contract types

---

**Ready to start? Use `/gig` to open the main menu and begin your contract journey!**

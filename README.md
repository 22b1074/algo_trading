# 📈 Real-Time Algorithmic Trading Engine

A high-performance C++ trading system that processes live market orders via TCP sockets, detects **arbitrage opportunities**, and executes optimal trades in real-time.

---

## 🚀 What It Does

| Part | Strategy | Description |
|------|----------|-------------|
| **1** | Market Making | Matches buy/sell orders on single stocks; executes counter-trades at optimal prices |
| **2** | Arbitrage Detection | Identifies profit opportunities across **multi-asset synthetic instruments** |
| **3** | Quantity-Aware Arbitrage | Extends Part 2 with partial fills and quantity tracking |

---

## 🛠️ Technical Highlights

### **C++ Features**
- **Socket Programming** — Raw TCP client-server using `<sys/socket.h>`, `<netinet/in.h>`
- **STL Containers** — `std::map`, `std::vector`, `std::pair` for O(log n) order book lookups
- **Stream Parsing** — `std::istringstream` / `std::stringstream` for real-time message parsing
- **Memory Efficiency** — In-place string processing, no external dependencies

### **Data Structures**
```
Order Book:     std::map<stock, pair<price, signal>>     → O(log n) access
Asset Matrix:   std::map<stock, vector<int>>             → Tracks coefficients per order
Validity Mask:  std::vector<bool>                        → Prunes cancelled orders
Arbitrage Set:  std::vector<pair<vector<string>, int>>   → Stores profitable combos
```
### **Algorithm**
- **Subset Enumeration** — Recursive generation of all valid order combinations
- **Linear Combination Check** — Detects zero-sum asset positions with negative cost (= profit)
- **Greedy Selection** — Picks maximum-profit arbitrage from candidate set

---

## 💡 What This Project Does

### Part 1: Smart Order Matching
When someone wants to buy a stock, the system checks if there's a seller at a good price — and makes the trade instantly.

```
📥 Incoming: "Buy APPLE at $430"
🤖 System: "Found seller at $430 → TRADE EXECUTED"
```

### Part 2: Finding Hidden Profits
Sometimes, combining multiple trades creates **guaranteed profit**. The system scans all possible combinations to find these opportunities.

```
📥 Orders: Buy X, Sell Y, Buy Z...
🤖 System: "If I do trades 1+3+5 together → $5 profit guaranteed!"
```

### Part 3: Handling Real Quantities
Real trading involves quantities (100 shares, 500 shares, etc.). This version tracks exactly how many shares are available and executes partial trades.

---

## 🧠 The Smart Part

The system uses a technique called **subset enumeration** — it's like checking every possible combination of Lego pieces to see which ones fit perfectly.

| Scenario | What Happens |
|----------|--------------|
| New buy order comes in | Check if any sell order matches |
| Prices don't align | Skip it ("No Trade") |
| Found a profitable combo | Execute all trades, bank the profit |

---

## 🔧 Technical Skills Demonstrated

| Skill | Why It Matters |
|-------|----------------|
| **C++ Programming** | Industry standard for high-speed trading |
| **Network Programming** | Handles live data streams |
| **Algorithm Design** | Finds optimal solutions fast |
| **Data Structures** | Organizes thousands of orders efficiently |

---

## 📁 Files in This Project

| File | Purpose |
|------|---------|
| `trader.cpp` | The brain — all trading logic lives here |
| `receiver.h` | Listens for incoming orders |
| `iml.cpp` | Simulates a stock exchange sending orders |
| `inputs/` | Sample market data to test with |
| `outputs/` | What the system should produce |

---
*Simulates real hedge fund trading logic, optimized for speed and profitability.*


---

*This project simulates what happens inside hedge funds and trading firms — just on a smaller scale.*

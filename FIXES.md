# Trading Bot Fixes - October 21, 2025

## Critical Fixes Applied

### 1. **CRITICAL: pip_size Variable Bug** ✅ FIXED
**File:** `src/main_bot.py`
**Issue:** Variable `pip_size` was used before definition on line 180
**Fix:** Moved pip_size calculation (lines 185-194) to before its first use
**Impact:** Prevents NameError crash when executing trades

### 2. **Margin-Based Position Limit** ✅ IMPLEMENTED
**File:** `src/main_bot.py`
**Feature:** Added `check_margin_level()` function
**Behavior:** Bot will NOT open new trades when margin level drops below 700%
**Implementation:** 
- Checks margin before scanning for opportunities
- Checks margin before each individual trade execution
- Continues monitoring existing positions even when margin is low

### 3. **Pip Calculation Fix** ✅ FIXED
**File:** `src/main_bot.py`
**Issue:** Potential 10x pip calculation error (50 pips showing as 500 pips)
**Fix:** 
- Properly calculates `pip_size` based on broker digits (5-digit vs 4-digit)
- For 5-digit brokers: `pip_size = point * 10`
- For 4-digit brokers: `pip_size = point`
- Added detailed logging to show pip_size, point, and digits for debugging

### 4. **Enhanced Error Handling** ✅ FIXED
**Files:** `src/main_bot.py`, `src/core/market_analyzer.py`
**Fixes:**
- Replaced 6 bare `except:` clauses with specific `except Exception as e:`
- Added proper logging for all exceptions
- Added None checks for MT5 API calls (`mt5.positions_get()`, etc.)
- Added division by zero protection in pip calculations
- Added try-except blocks around all trade execution logic

### 5. **Oil/Commodity Support** ✅ ADDED
**File:** `src/utils/asset_detector.py`
**Feature:** Added detection for oil symbols
**Supported:** USOIL, UKOIL, WTI, BRENT, CL, and any symbol containing "OIL"
**Returns:** Asset type 'commodity' for oil symbols

## Why Gold, Oil, and Crypto Weren't Trading

### Root Cause
The `main_bot.py` uses a **simple MA20 crossover strategy** that:
- Only checks if price > MA20 (BUY) or price < MA20 (SELL)
- Has a fixed 65% confidence threshold
- Doesn't use the advanced strategies in `trading_bot.py`

### Solutions
1. **Use `trading_bot.py` instead** - It has:
   - 6 Forex strategies
   - 4 Crypto strategies  
   - 3 Metals strategies
   - Asset-specific logic for Gold, Crypto, etc.

2. **Or modify `main_bot.py`** to:
   - Lower confidence threshold for metals/crypto
   - Add asset-specific strategy logic
   - Increase scan frequency for 24/7 assets (crypto)

## Recommended Next Steps

1. **Test the fixed bot on DEMO account first**
2. **Monitor the logs** to verify pip calculations are correct
3. **Check margin level** is being logged properly
4. **Consider switching to `trading_bot.py`** for full strategy support
5. **Add symbols to config.yaml**:
   ```yaml
   symbols:
     # Forex
     - EURUSD
     - GBPUSD
     # Metals
     - XAUUSD  # Gold
     - XAGUSD  # Silver
     # Oil
     - USOIL
     - UKOIL
     # Crypto
     - BTCUSD
     - ETHUSD
   ```

## Testing Checklist

- [ ] Verify pip_size is calculated correctly (check logs)
- [ ] Verify SL/TP distances are correct (e.g., 30 pips = 0.00030 for EURUSD)
- [ ] Verify margin level check works (test with low margin)
- [ ] Verify trades execute on Gold (XAUUSD)
- [ ] Verify trades execute on Oil (USOIL/UKOIL)
- [ ] Verify trades execute on Crypto (BTCUSD)
- [ ] Verify bot stops trading when margin < 700%
- [ ] Verify error messages are logged properly

## Log Output Examples

### Correct Pip Calculation (5-digit broker)
```
📊 Position sizing:
   Account balance: $10,000.00
   Risk per trade: 0.50% = $50.00
   Pip size: 0.0001 (point: 0.00001, digits: 5)
   SL: 30 pips = 0.00030 price distance
   TP: 60 pips = 0.00060 price distance
   Calculated lot size: 0.16
```

### Margin Check
```
✅ Margin level OK: 1250.50%
```

or

```
⚠️  Margin level too low: 650.25% (minimum: 700%)
⚠️  Margin level below 700% - skipping new trades
```

## Files Modified

1. `src/main_bot.py` - Critical fixes + margin check + pip calculation
2. `src/core/market_analyzer.py` - Fixed bare except clauses
3. `src/utils/asset_detector.py` - Added oil/commodity detection

## Backup

Original files backed up in: `/home/ubuntu/multi-asset-trading-bot/`
Fixed files in: `/home/ubuntu/trading-bot/`

A pure Price Action based trading strategy strips away lagging mathematical indicators (like RSIs, EMAs, or MacD) and treats the raw candlestick chart as the primary source of truth. In an execution environment, price action is the visual representation of the real-time balance between supply (sellers) and demand (buyers).

Instead of focusing on arbitrary geometric chart shapes, a quantitative price action framework relies on Market Structure Shifts (MSS) and Liquidity Pools.
1. The Core Concept: Market Structure & Order Flow

Market structure moves in a continuous cycle of expansion, retracement, and reversal.

    Bullish Structure: Characterized by successive Higher Highs (HH) and Higher Lows (HL). Institutional order flow is actively protecting previous swing lows.

    Bearish Structure: Characterized by Lower Highs (LH) and Lower Lows (LL). Order flow is protecting previous swing highs.

    Market Structure Shift (MSS): This occurs when a trending market fails to sustain its direction and violently breaches the last structural swing level (a Higher Low in an uptrend, or a Lower High in a downtrend). This represents a structural change in order flow.

2. The Execution Framework: The "Liquidity Sweep & Fail" Strategy

This specific market-taking strategy focuses on exploiting stop-hunting behavior around major structural turning points (Key Highs and Lows) where retail stop-loss orders cluster (Liquidity Pools).

   (Trend Peak)  -- [Swing High Liquidity Pool]
        /\              __
       /  \    Sweep   /  \
  ____/    \__________/    \       <-- Trap / Fakeout (Aggressive Selling Influx)
            \        /      \____
             \      /            \
              \____/              \ <-- Market Structure Shift (Entry Trigger)
            (Swing Low)

Step A: Identity the Liquidity Pool

Identify clean, obvious daily or hourly swing highs (Buy-side Liquidity) or swing lows (Sell-side Liquidity). These are areas where thousands of resting limit orders reside.
Step B: The Liquidity Sweep (The Hunt)

Price aggressively drives past the key swing level. This tricks breakout traders into entering the market while simultaneously triggering the stop-losses of counter-trend traders.
Step C: The Displacement and Reversal

Instead of accelerating in the breakout direction, the asset immediately faces massive institutional counter-orders. Price closes back inside the old range, creating a long candlestick wick (a pin-bar or shooting star footprint).
Step D: Market Structure Shift (The Confirmation)

On a lower execution timeframe (e.g., if analyzing the setup on a 1-hour chart, drop to a 5-minute chart), wait for price to break cleanly below the most recent swing low that caused the sweep.
3. C++ Implementation for Automated Price Action Parsing

In high-frequency or algorithmic trading, "wicks" and "structural breaks" can be quantified explicitly. The following program detects a Bearish Liquidity Sweep (a sweep of a key resistance high followed by an immediate displacement down).

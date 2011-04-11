This information can all be extracted from the source code, but that's not very accessible for modders. Some bits that have been asked about:

### Things that give you money periodically.

Attach the CashTrickler trait to the actor which should give money. It will give a fixed amount every N ticks to the player which owns it.

**Requires**: Nothing, although you possibly want Capturable to make it useful.  
**Conflicts with**: Nothing
```
CashTrickler:
  Amount: 10        # amount of money to give each time
  Period: 50        # number of ticks to wait between giving money
  ShowTicks: true   # whether to show the cash tick indicators (+$10 rising from building)
  TickLifetime: 30  # how long the cash tick indicator should be shown for
  TickVelocity: 1   # pixels/tick upward movement of the cash tick indicator
```

### Quickly document your favorite trait here!
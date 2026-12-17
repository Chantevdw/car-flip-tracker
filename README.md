# Car Flips — auction car tracker

A free, offline, single-file tracker for buying cars at auction — for flipping
as a side hustle, or for family. Track each car from *Watching* to *Sold* and
see what you really made.

**Nothing is ever uploaded.** Everything is stored only in the browser on the
device you use. No accounts, no cloud, no cost.

## Run it

- **On your phone:** once GitHub Pages is on, open
  `https://chantevdw.github.io/car-flip-tracker/` and use **Add to Home Screen**.
- **On a computer:** double-click **`index.html`**.

To see how it works, open **Settings → Add example cars**.

## What it does

- **Quick fill** — paste a GoBid/Aucor link, or copy the whole listing page
  (press and hold → Select all → Copy) and paste it. It fills in year, model,
  gearbox, mileage, code, retail value, current bid, lot, auction house, and
  notes like *Starts* and *Key*. Anything it can't read stays blank.
- **Auction houses & fees** — pick the auction house and its commission,
  minimum commission, admin fee, VAT, payment deadline and storage fill in.
  Presets for GoBid, Aucor, Michael James, WeBuyCars, other auctions and
  private sales; edit them in **Settings** and tick **Confirmed** once checked.
- **Suggested max bid** — from the retail value, your target profit, sell %,
  paperwork, repairs and a bigger buffer for blind buys. Warns when the current
  bid is already past it.
- **Costs** — hammer, fees and VAT, plus repairs, transfer, roadworthy, tyres,
  valet, storage, etc.
- **Personal vs Flip** — personal cars are tracked but kept out of profit stats.
- **Dashboard** — total and average profit, return, days to sell, money tied up,
  auctions won vs lost.
- **Bid calculator** — choose an auction house and enter a retail value to get
  the highest hammer bid that still leaves your profit.
- **Settings** — auction fees, your flipping rules, backup/restore, CSV export.

> GoBid's preset comes from GoBid's own invoice calculator: 5% buyer's premium,
> R3 050 document + R310 admin fee, and 15% VAT on the bid *and* the fees
> (paying cash adds 2%). Aucor's (10% + R2 600 + VAT) is from one catalogue.
> The rest are placeholders — confirm them before relying on them.

## Moving data between devices

**Settings → Download backup** on one device, then **Restore from backup** on
the other. Backup files (`car-flips-backup-*.json`) are git-ignored.

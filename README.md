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

- **Cars** — details, auction house and lot, source (bank repo, fleet, …), whether
  you viewed it or had a condition/DEKRA report, retail value and your max bid.
- **Costs** — hammer price, buyer's commission, admin fee and VAT, plus repairs,
  transfer, roadworthy, tyres, valet, storage, etc.
- **Live warnings** — % of retail paid, over your max bid, Code 3/4, blind buy.
- **Personal vs Flip** — personal cars are tracked but kept out of profit stats.
- **Dashboard** — total and average profit, return, days to sell, money tied up,
  auctions won vs lost.
- **Bid calculator** — works backwards from your selling price and target profit
  to the highest hammer bid, after fees, paperwork, repairs and a risk buffer.
- **Settings** — default fees, backup/restore, CSV export.

> Fee defaults (10% commission, R3 000 admin, VAT on fees) are estimates —
> set them to each auction house's actual terms.

## Moving data between devices

**Settings → Download backup** on one device, then **Restore from backup** on
the other. Backup files (`car-flips-backup-*.json`) are git-ignored.

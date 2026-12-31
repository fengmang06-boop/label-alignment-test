# Label alignment test sheets for A4 and US Letter

If the first row of address labels fits but the last row misses, moving the entire page can make the first row worse. Two plain-paper prints can show whether to check scaling, position, or paper feed.

[**Run the free two-print check in your browser**](https://sheetnudge.comet-mink-8698.chatgpt.site/label-alignment-test?utm_source=github) · [A4 test PDF](./A4-Gauge.pdf) · [US Letter test PDF](./Letter-Gauge.pdf) · [日本語の手順](./JA.md)

## Use the test offline
1. Choose **Code → Download ZIP**, extract the folder, then open **Check.html** in a desktop browser. The calculator needs no server, packages, sign-in, or upload. Keep the two PDFs beside it.
2. Pick the right sheet size. Print the matching PDF twice using **Actual size / 100%**, portrait, with Fit and borderless expansion disabled. Keep the same printer, tray, orientation, and settings. For a print shop, run both tests on the machine that will print the job.
3. Measure from each paper edge to the center of its nearest cross. Record distances in **millimeters**, in the order **left, right, top, bottom**. The target is 20 mm at every cross. Enter both sets in Check.html. Mark the checkbox if lines tilt or curve.
4. After any change, hold a fresh plain-paper proof behind the unused sheet against light. Inspect all four corners, the bottom row, and any barcode. Thick sticker stock may feed differently.

## Worked examples

| Print 1 (mm) | Print 2 (mm) | What to try |
|---|---|---|
| 22, 18, 20, 20 | 22, 18, 20, 20 | The artwork is 2 mm right. Move it 2 mm left. |
| 20, 20, 20, 22 | 20, 20, 20, 22 | The vertical span shrank. Check Fit and paper size before changing the PDF. |
| 20, 20, 20, 20 | 21, 19, 20, 20 | The feed changed. Re-seat the guides and retest. Avoid a fixed correction. |
| 20, 20, 20, 20 | 20, 20, 20, 20 | If the sheet still misses, check the template code, margins and row spacing. |

The calculator compares corresponding edges. A difference over 0.5 mm stops correction. Average distances less than 0.25 mm from every target count as centered. An axis span change over 0.5 mm suggests scale drift. Measurements outside 14–26 mm or estimated scale errors over 3% require a fresh setup. These are screening rules, not printer tolerances. The checker cannot measure die cuts or correct skew. It has been tested digitally, without physical printer trials.

## Optional PDF correction

I make SheetNudge. The [online checker](https://sheetnudge.comet-mink-8698.chatgpt.site/label-alignment-test?utm_source=github) can carry your readings into the free first-page PDF tool in the same tab. Your PDF stays on your device. The site counts anonymous actions. The offline checker above works independently and sends no analytics.

For repeated multi-page work I also sell SheetNudge Studio for **US$6.90 once** per business user. It saves local printer profiles and corrects all pages in a single PDF. Test a free page first. Both tools require a flat portrait A4 or Letter PDF, one size throughout, up to 100 pages and 30 MB. Use current desktop Chrome or Edge. No purchase is needed for any of the checks in this repository.

For a public issue, use made-up readings only. Never attach customer addresses, order details or production files.

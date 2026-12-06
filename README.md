# Home Organizer Dimensions

Listed sizes of 65 home organizers (cabinet, under-sink, drawer, fridge, closet, under-bed and narrow-gap products), collected by [HomeOrganify](https://homeorganify.com/) for its product reviews.

Use it to check whether an organizer fits a space before you buy, or as reference data for your own guides, tools or research.

## Files

- [`organizer-dimensions.csv`](organizer-dimensions.csv): one row per product.

| Column | Meaning |
|---|---|
| `product` | Product name as reviewed |
| `spaces` | Where it is meant to go, separated by `\|`: `cabinet`, `undersink`, `drawer`, `fridge`, `counter`, `gap`, `floor`, `closet`, `underbed`, `cubby` |
| `width_in` | Width in inches. For expandable products, the smallest width |
| `width_max_in` | Largest width for expandable products, empty otherwise |
| `depth_in` | Depth in inches, front to back. Empty when the listing does not give it |
| `height_in` | Overall height in inches. Empty when the listing does not give it |
| `can_rotate` | `yes` if the product can sit either way round (width and depth swapped) |
| `note` | Size variant used, or anything that affects the fit |
| `review_url` | The HomeOrganify review. Empty until the review is published |

## Where the numbers come from

Each size is the outside dimension stated on the product listing or in its spec table, as quoted in the HomeOrganify review. We have not measured the products ourselves. Where a listing gave two different figures, the larger one is used and the note says so. Listings change, so check the current listing before you buy.

Quick facts from the data:

- 13 of 65 listings (20%) give no overall height, and 6 give no depth.
- 5 of the 17 cabinet organizers with a listed depth are deeper than 12 inches, the standard wall cabinet depth according to [KraftMaid](https://www.kraftmaid.com/kraftmaid/kitchen-cabinet-sizes).
- Fixed-width under-sink organizers are 7.5 to 12 inches wide.
- Under-bed organizers need 5.9 to 7 inches of clearance.

## Check a space online

The [Will It Fit? organizer size checker](https://homeorganify.com/will-it-fit-organizer-size-checker/) runs this data in the browser. Enter the inside measurements of a cabinet, drawer, fridge shelf or gap and it lists what fits and what misses by an inch or two.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can copy, adapt and use the data for any purpose, including commercial use, as long as you credit **HomeOrganify** with a link to <https://homeorganify.com/>.

Suggested credit: `Data: HomeOrganify (homeorganify.com), CC BY 4.0`

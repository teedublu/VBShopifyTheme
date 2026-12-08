# Older listeners: choose-your-own adult pack

Branch `claude/older-listeners-cyo-adult-pack`. Draft theme `VBShopifyTheme/claude/older-listeners-cyo-adult-pack` (#203191419264).

## What changed

- **`templates/product.cyo-starterpack-adult.json`** (new): a second instance of the Bundle
  Builder app's `pack-builder` block, copied from `product.cyo-starterpack.json` (the kids
  "Choose Your Own Starter Pack"). The block's `collection` setting is scoped to
  `audiobooks-for-older-listeners`, so the picker only ever offers the 35 adult classics in that
  collection (not the player, which also sits in that collection but isn't on the app's eligible
  list). Copy ("Choose any [n] classics") and accent colour (`#4cb6ac`, the site's teal, vs the kids
  pack's orange) are adjusted for the adult audience; everything else (hide theme buttons, summary
  background, main-product block layout) matches the proven kids template.
- **`templates/collection.audiobooks-older-listener.json`**: dropped the dead `disabled: true`
  hero overlay section (inert leftover, never rendered). Added a `promotion_image` grid tile
  ("Build your own pack") at position 6 linking to `shopify://products/choose-your-own-adult-pack`,
  same visual pattern as the existing "Voxblock for older listeners" tile at position 4.

Verified on the draft theme: the collection page renders identically apart from the new tile
(screenshotted), and the new tile's copy/image/link render correctly.

## Still needed before this is live

The product itself, **`choose-your-own-adult-pack`**, does not exist yet in Shopify — "Start
building" currently 404s. Creating the Shopify product record is the easy part; the harder part is
that the Bundle Builder app ([[project_voxblock_bundle_builder_app]]) needs its own setup for a new
pack product (pack size, player-colour variants, the price split the `pack-expand` cart function
uses) the same way "Choose Your Own Starter Pack" was set up — that's app configuration, not theme
files, and isn't something these tools can reach. Needs Tom to either set it up via the app's own
admin UI, or say go-ahead with specifics (title, price, how many books per pack) so a draft product
can be created and then wired up in the app.

## House flow

Per [[reference_theme_build_flow]]: branch pushed, draft theme built and verified, **no PR opened**
— only once Tom says the branch is ready.

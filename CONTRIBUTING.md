# Contributing

The files in `brands/` are generated from the computed CSS of each product's public home page, so please don't edit them by hand. If a value is wrong, open an issue instead and we regenerate the file.

## Report a wrong value

Use the "Wrong value" issue template and give:

- the brand and the file (for example `brands/linear/DESIGN.md`)
- the token (for example `colors.primary` or `typography.headline-display`)
- the value in the file, and the value you see on the live page (devtools, Computed tab)

## Ask for a brand

Open an issue with the brand's name and its public home page. We only add products whose `robots.txt` allows our crawler, and whose home page has a readable headline and a filled primary button.

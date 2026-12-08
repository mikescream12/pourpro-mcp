# PourPro Concrete Calculator (MCP)

Free, read-only concrete calculator tools for AI agents, from [PourPro](https://apps.apple.com/app/id6825416332), the iPhone AR concrete estimator by Rawbales.

Remote MCP server (Streamable HTTP, no authentication): `https://getpourpro.com/mcp`

## Tools
- `calculate_slab_concrete`: length/width (ft) and thickness (in) to cubic feet, cubic yards, and order quantity with waste (default 10%).
- `calculate_bag_count`: volume or slab size to 40, 60, and 80 lb bag counts (yields 0.30 / 0.45 / 0.60 cu ft).
- `calculate_footing_or_column`: rectangular footing or round column/sonotube to volume, yards, and bags.
- `convert_concrete_units`: cubic feet, yards, inches, meters, liters.

All tools are pure math with `readOnlyHint: true`. No account or configuration needed.

## Example
"How many 80 lb bags of concrete for a 12x12 ft slab 4 inches thick?" returns 88 bags (48 cu ft plus 10% waste).

## Privacy
These tools collect no personal data and store nothing. See https://getpourpro.com/privacy and https://getpourpro.com/terms. Support: mike@rawbales.com (Rawbales).

## License
MIT

ROAs may invalidate certain BGP announcements and you as an operator may want to override that. This Smart Validator allows you to ignore ROAs that would otherwise affect certain prefixes.

By adding a filter the Validator will ignore any RPKI prefixes that overlap with the filter's prefix. If you use this option, it will be as though no ROAs exist for this prefix. Once you add a filter, an entry will be added to the "Current filters" table.

## Suggested ROA Filters

The Smart Validator calculates suggestive filters of ROAs which are in conflict with BGP announcements. This ROAs may affect your network activity badly. Clicking on the 'Block' button will remove this ROA and any other ROA affiliated with it, this will eliminate any possibility of network issues resulting from this ROA.
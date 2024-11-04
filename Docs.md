Welcome to Geckotail docs!
Docs last updated at: 05/11/2024. There's a lot of work left, so please have patience!

# Usage example 

```js
const Geckotail = require("geckotail");
const geckoClient = new Geckotail();

async function tonDexList () {
    const tonDexes = await geckoClient.getDexes("ton"); 
    console.log(tonDexes); 
}

tonDexList();

/**
 * Expected response :
 * 
 * {
 *   data: [
 *      { id: 'stonfi', type: 'dex', attributes: [Object] },
 *       { id: 'dedust', type: 'dex', attributes: [Object] },
 *       { id: 'stonfi-v2', type: 'dex', attributes: [Object] }
 *   ],
 *   links: {
 *       first: 'https://api.geckoterminal.com/api/v2/networks/ton/dexes?page=1',
 *       prev: null,
 *       next: null,
 *       last: 'https://api.geckoterminal.com/api/v2/networks/ton/dexes?page=1'
 *   }
 *   }
 */
```

# Available methods

## Simple

[.getMultiplePrices(network, addressArray)](https://github.com/xooolod/Geckotail/blob/main/index.js#L117) 

Gets USD prices of multiple tokens on a network.
Parameters:
- **REQUIRED** `network` _String_: network ID. For example, "eth"
- **REQUIRED** `addressArray` _Array_: Array of token addresses.

**Usage:**

[To be added soon]

## Networks

[.getNetworks(page)](https://github.com/xooolod/Geckotail/blob/main/index.js#L131)
Gets list of supported networks
Parameters: 
- **OPTIONAL** `page` _Number_: Page through results. 

**Usage:**
```js
const Geckotail = require("geckotail");
const geckoClient = new Geckotail();

async function getNetworks () {
    const networks = await geckoClient.getNetworks(); 
    console.log(networks); 
}

getNetworks(); ```

## Dexes

[.getDexes(network)](https://github.com/xooolod/Geckotail/blob/main/index.js#L144)
Gets a list of supported dexes on a network
Parameters: 
- **REQUIRED** `network` _String_: Network ID. For example, "ton" or "sol".
- **Optional.** `page` _Number_: Page through results.

**Usage:**
```js
const Geckotail = require("geckotail");
const geckoClient = new Geckotail();

async function tonDexList () {
    const tonDexes = await geckoClient.getDexes("ton"); 
    console.log(tonDexes); 
}

tonDexList();```




Windows installation
===

### Community guides
- [Trade.tf's guide](http://steamcommunity.com//sharedfiles/filedetails/?id=377558673)

The following are instructions for running the auto-trader plugin on Windows.

1. Install [Node.js](http://nodejs.org/)
2. Install [Git](http://git-scm.com/downloads)
3. Install the dependencies found [here](https://github.com/NodePrime/ursa#testing).
  - You should have installed OpenSSL, Python (2.7) and Microsoft Visual Studio C++
4. Open a command prompt
5. Run the following commands
  1. `git clone https://github.com/alvinl/stem.git`
  2. `cd stem`
  3. `npm install`
  4. `npm install git://github.com/alvinl/auto-trader.git`
6. (Optional) If you want to use your sentry (ssfn) file that the Steam client uses or your sentry hash from using [Backpack.tf's automatic bot](https://bitbucket.org/srabouin/backpack.tf-automatic/) you can do so by importing them via the [import-scripts](https://github.com/alvinl/auto-trader#scripts).
7. Create 2 config files inside the `stem` folder with the example config found found [here](#config). One should be named `auto.json` and the other `auto2.json`
  1. Fill out the username and password properties for `auto.json` with the first account you'll be using to trade farm.
  2. Fill out the username and password properties for `auto2.json` with the account that the first account will be trading with.
  3. Fill out the `initBot` and `initTradeBot` properties in both files (`auto.json` and `auto2.json`) with the steamID's of the accounts that will be trading each other. For example, if the steamID of the first account is `1234` then make sure both configs have their `initBot` properties set to `1234`. Same thing with the `initTradeBot` properties except use the 2nd bots steamID. Both the `auto.json` and `auto2.json` files should have the same values for `initBot` and `initTradeBot`.
8. Start the first bot by entering the following command in your command prompt:
  - `node bin/stem auto.json`
9. Open another command prompt and type the following commands to start the 2nd bot:
  - `cd stem`
  - `node bin/stem auto2.json`

Remember to check the [notes](https://github.com/alvinl/auto-trader#notes) section and available [commands](https://github.com/alvinl/auto-trader#commands)

## Troubleshooting
- Try restarting your computer.
- If you're on 64bit and having issues running the first `npm install` command see this [this](https://github.com/TooTallNate/node-gyp/wiki/Visual-Studio-2010-Setup).
- [ENOENT stat 'C:\Users\RT\AppData\Roaming\npm'](http://stackoverflow.com/a/25095327)
- Verify that the 2 accounts that are trading each other have at least 5 tf2 items (the bot will only trade metal by default) and that they are friends with each other.
- Open an [issue](https://github.com/alvinl/auto-trader/issues) if receive any other errors.

### Config
```json
{

  "username": "your_steam_username",
  "password": "your_steam_password",
  "admins": ["76561198042819371", "76561198042819371"],
  "plugins": ["auto-trader"],

  "initBot": "76561198089129440",
  "initTradeBot": "76561198089063899",

  "inventories": ["tf2"],

  "cratesOnly": false,

  "notifyThreshold": 5500

}
```
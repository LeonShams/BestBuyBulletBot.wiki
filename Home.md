# Usage

To start the bot just enter the following in your shell

```bash
3b-bot
```

### Setting URLS to track

To set a URL for the bot to track run the following

```bash
3b-bot add-url
```

This will then prompt you for the URL and the optional input of quantity (hit enter if you want to skip).

### Removing URLS

To remove URLs you have 2 options:
Removing individual URLs

```bash
3b-bot remove-url
```

and removing all URLs

```bash
3b-bot clear-urls
```

### View set URLS

To view a list of the currently set URLs

```bash
3b-bot view-urls
```

### Viewing and modifying the settings

To view the current settings run

```bash
3b-bot view-settings
```

Set how much money the bot is allowed to spend.

```bash
3b-bot set-funds
```

Set the tax for your state. Used in price prediction for auto-checkout.

```bash
3b-bot set-tax
```

Enable/disable auto-checkout.

```bash
3b-bot set-auto-checkout
```

Enable/disable headless (browser visibility) checkout.

```bash
3b-bot set-headless
```

Set the sound to be completely disabled, to play once on item restock, or play repeatedly on item restock.

```bash
3b-bot set-sound
```

Set how many threads to allocate to tracking each URL (will not affect auto-checkout).

```bash
3b-bot set-speed
```

Reset settings to the defaults.

```bash
3b-bot reset-settings
```

### Setting your Best Buy login credentials

To automatically login to Best Buy the bot needs to know your email, password, and CVV. Don't worry all credentials will be encrypted and safely stored on your machine.

To set your credentials run

```bash
3b-bot set-creds
```

To clear your credentials and optionally reset your access password

```bash
3b-bot clear-creds
```

To view your credentials

```bash
3b-bot view-creds
```

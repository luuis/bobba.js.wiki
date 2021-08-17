# Requirements 
To get started, you need to have Node.js and the npm package manager installed, you can download both from the [Node website](https://nodejs.org/).

# Installation
```sh-session
npm install bobba
```

In your application, import the `HabboAPI` class from the `bobba` library.

```js
const { HabboAPI } = require('bobba');
```

Creates an instance of the `HabboAPI` class by passing an object with the string parameter `hotel`.

```js
// Using enums
const bobba = new HabboAPI({ hotel: HabboHotel.ES });

// or
// Using string
const bobba = new HabboAPI({ hotel: 'es' });
```

The list of available hotels are:
| Hotel | Using string | Using enums |
|-------|--------------|-------------|
| sandbox.habbo.com | `'sandbox'` | `HabboHotel.SANDBOX` |
| habbo.com | `'com'` | `HabboHotel.COM` |
| habbo.com.br | `'com.br'` | `HabboHotel.BR` |
| habbo.com.tr | `'com.tr'` | `HabboHotel.TR` |
| habbo.de | `'de'` | `HabboHotel.DE` |
| habbo.es | `'es'` | `HabboHotel.ES` |
| habbo.fi | `'fi'` | `HabboHotel.FI` |
| habbo.it | `'it'` | `HabboHotel.IT` |
| habbo.nl | `'nl'` | `HabboHotel.NL` |
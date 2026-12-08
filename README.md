[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=handle-captcha-puppeteer&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=handle-captcha-puppeteer&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=handle-captcha-puppeteer&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=handle-captcha-puppeteer&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>


# How to Handle CAPTCHA With Puppeteer

- [How to Handle CAPTCHA With Puppeteer](#how-to-handle-captcha-with-puppeteer)
  * [Using puppeteer-extra-plugin-stealth to handle CAPTCHA](#using-puppeteer-extra-plugin-stealth-to-handle-captcha)
  * [Using Web Unblocker with Node.JS](#using-web-unblocker-with-nodejs)
  * [What does handling CAPTCHA with Puppeteer mean?](#what-does-handling-captcha-with-puppeteer-mean)
  * [Practical use cases](#practical-use-cases)
  * [Why choose Oxylabs?](#why-choose-oxylabs)
  * [FAQ](#faq)
  * [Learn more](#learn-more)
  * [Contacts](#contacts)

## What does handling CAPTCHA with Puppeteer mean?

A CAPTCHA is not usually shown at random: it is the result of a site deciding that a visitor looks
automated. Handling it with Puppeteer therefore means removing the reasons it was triggered —
headless giveaways, a default fingerprint, a datacenter IP — rather than solving the puzzle itself.

This guide takes three steps in order. First it reproduces the problem with plain Puppeteer. Then it
adds `puppeteer-extra-plugin-stealth`, which normalises the most obvious automation signals. Finally
it routes requests through Web Unblocker, which handles proxy selection, fingerprinting, rendering
and retries on the server side, so the page arrives without a browser of your own in the loop.

To collect data from protected websites, your requests have to handle CAPTCHA. Puppeteer, a Node.js library with a user-friendly API for managing Chrome/Chromium via the DevTools Protocol, can help. It can run in full-browser mode instead of headless mode.

Well, why isn’t Puppeteer enough? Automated access using Puppeteer often triggers CAPTCHA or blocks as websites detect the automation.

Let’s validate it using the following steps:

### 1. You must have Node.JS installed on your system.

Create a new Node.JS project and install Puppeteer using the following `npm` command:

```npm i puppeteer```

### 2. Import the Puppeteer library in your Node.JS file.

```const puppeteer = require('puppeteer');```

### 3. Create a new browser instance in headless mode and a new page using the following code:

```
(async () => {
  // Create a browser instance
  const browserObj = await puppeteer.launch();

  // Create a new page
  const newpage = await browserObj.newPage();
```

### 4. Since we need to take the screenshot on the desktop device, we can set the viewport size using the following code:

```
  // Set the width and height of viewport
  await newpage.setViewport({ width: 1920, height: 1080 });
```

The setViewPort() method sets the size of the webpage. You can change it according to your device requirements. 

### 5. After that, navigate to a page URL (that you think is a CAPTCHA-protected page) and take a screenshot. 

For demonstration purposes, the code uses Oxylabs [scraping sandbox](https://sandbox.oxylabs.io/products). Remember to close the browser object at the end.

```
  const url = 'https://sandbox.oxylabs.io/products';

  //  Open the required URL in the newpage object
  await newpage.goto(url);
  await newpage.waitForNetworkIdle(); // Wait for network resources to fully load

  // Capture screenshot
  await newpage.screenshot({
    path: 'screenshot.png',
  });

  // Close the browser object
  await browserObj.close();
})();
```

This is what the complete code looks like:

```
const puppeteer = require('puppeteer');

(async () => {
  const browserObj = await puppeteer.launch();
  const newpage = await browserObj.newPage();
  await newpage.setViewport({ width: 1920, height: 1080 });

  const url = 'https://sandbox.oxylabs.io/products';

  await newpage.goto(url);
  await newpage.waitForNetworkIdle();
  await newpage.screenshot({
    path: 'screenshot.png',
  });

  await browserObj.close();
})();
```

## Using puppeteer-extra-plugin-stealth to handle CAPTCHA

Here is the step-by-step procedure for handling CAPTCHA this way: 

### 1. To start, you need to install the `puppeteer-extra` and `puppeteer-extra-plugin-stealth` packages.

```
npm install puppeteer-extra-plugin-stealth puppeteer-extra
```

### 2. After that, import the following required libraries in your Node.JS file:

```
const puppeteerExtra = require('puppeteer-extra');
const Stealth = require('puppeteer-extra-plugin-stealth');

puppeteerExtra.use(Stealth());
```

### 3. The next step is to create the browser object in headless mode, navigate to the URL and take a screenshot.

```
(async () => {
    const browserObj = await puppeteerExtra.launch();
    const newpage = await browserObj.newPage();
  
    await newpage.setViewport({ width: 1920, height: 1080 });
  
    await newpage.setUserAgent(
      'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/114.0.0.0 Safari/537.36'
    );
  
    await newpage.goto('https://sandbox.oxylabs.io/products');
    await newpage.waitForNetworkIdle(); // Wait for network resources to fully load
  
    await newpage.screenshot({ path: 'screenshot_stealth.png' });
  
    await browserObj.close();
})();
```

The `setUserAgent` method sets a standard browser's User-Agent, so our headless browser presents a standard browser environment. Setting one of the common User-Agent strings keeps requests consistent for anti-bot mechanisms that analyze the User-Agent header.

Here is what our complete script looks like:

```
const puppeteerExtra = require('puppeteer-extra');
const Stealth = require('puppeteer-extra-plugin-stealth');

puppeteerExtra.use(Stealth());

(async () => {
    const browserObj = await puppeteerExtra.launch();
    const newpage = await browserObj.newPage();
  
    await newpage.setViewport({ width: 1920, height: 1080 });
  
    await newpage.setUserAgent(
      'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/114.0.0.0 Safari/537.36'
    );
  
    await newpage.goto('https://sandbox.oxylabs.io/products');
    await newpage.waitForNetworkIdle(); // Wait for network resources to fully load
  
    await newpage.screenshot({ path: 'screenshot_stealth.png' });
  
    await browserObj.close();
})();
```

## Using Web Unblocker with Node.JS

Web Unblocker uses AI to help users prevent CAPTCHA and gain access to public data from websites with advanced anti-bots implemented. To begin, you can send a basic query without any special options – the Web Unblocker tool will select the fastest CAPTCHA proxy, add all necessary headers, and provide you with the response body. 

### 1. Install the node-fetch and HttpsProxyAgent using the following command:

```npm install node-fetch https-proxy-agent```

### 2. [Sign up to Oxylabs](https://dashboard.oxylabs.io/en/?utm_source=github&utm_medium=referral&utm_content=handle-captcha-puppeteer&groupid=877) and get your credentials for using the API. 

### 3. Before importing the libraries, open the package.json file and enter these lines `"type": "module"`, for example:

```
{
  "type": "module",
  "dependencies": {
    "https-proxy-agent": "^7.0.4",
    "node-fetch": "^3.3.2",
    "puppeteer": "^22.6.5",
    "puppeteer-extra": "^3.3.6",
    "puppeteer-extra-plugin-stealth": "^2.11.2"
  }
}
```

Since the newest version of `node-fetch` is an ESM-only module, you can’t import it using the `require()` function. Learn more about it [here](https://www.npmjs.com/package/node-fetch#installation).

Next, import the required modules in your JS file using the `import-from` syntax:

```
import fetch from 'node-fetch';
import HttpsProxyAgent from 'https-proxy-agent';
import fs from 'fs';
```

The `fs` library can help save the response in an HTML file. 

### 4. Provide your user credentials and set up a proxy using `HttpsProxyAgent`.

```
const username = '<Your-username>';
const password = '<Your-password>';

(async () => {
    const agent = new HttpsProxyAgent.HttpsProxyAgent(
        `http://${username}:${password}@unblock.oxylabs.io:60000`
    );
```

### 5. Next, set the URL and issue a fetch request.

```
    // Ignore the certificate
    process.env['NODE_TLS_REJECT_UNAUTHORIZED'] = 0;

    const response = await fetch('https://ip.oxylabs.io/', {
        method: 'get',
        agent: agent,
    });
```

The environment variable `NODE_TLS_REJECT_UNAUTHORIZED` is set to zero so that Node.JS doesn't verify the SSL/TLS certificates. This is a required setting if you’re using Oxylabs’ Web Unblocker.

### 6. In the end, you can convert the response into text and save it in an HTML file.

```
    const resp = await response.text();
    fs.writeFile('result.html', resp.toString(), (err) => {
        if (err) throw err;
        console.log('Result saved to result.html');
    });
})();
```

Here is the complete script:
```
import fetch from 'node-fetch';
import HttpsProxyAgent from 'https-proxy-agent';
import fs from 'fs';

const username = '<Your-username>';
const password = '<Your-password>';

(async () => {
    const agent = new HttpsProxyAgent.HttpsProxyAgent(
        `http://${username}:${password}@unblock.oxylabs.io:60000`
    );

    // Ignore the certificate
    process.env['NODE_TLS_REJECT_UNAUTHORIZED'] = 0;

    const response = await fetch('https://ip.oxylabs.io/', {
        method: 'get',
        agent: agent,
    });

    const resp = await response.text();
    fs.writeFile('result.html', resp.toString(), (err) => {
        if (err) throw err;
        console.log('Result saved to result.html');
    });
})();
```

## Practical use cases

| Use case | Which approach fits |
| --- | --- |
| A one-off scrape of a lightly protected page | Plain Puppeteer, headful |
| A script that is challenged occasionally | `puppeteer-extra-plugin-stealth` |
| Unattended collection at volume | Web Unblocker, so access is handled server-side |
| Pages that need JavaScript rendered | Web Unblocker's built-in rendering |
| Visual checks and screenshots | Puppeteer locally, or a PNG response from Web Unblocker |
| Market-specific pages | A geo-targeted request, so the page matches the market |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Stability you can plan around:** an average 99.9% uptime, with 24/7 system maintenance by in-house engineers.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=handle-captcha-puppeteer&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Can Puppeteer solve a CAPTCHA?

No, and that is not the goal here. The goal is reliable access: a request that does not trigger a
challenge needs no solving.

### Does puppeteer-extra-plugin-stealth always work?

No. It normalises the best-known headless signals, which is often enough for simple protection and
not enough for sites that also weigh IP reputation and behaviour.

### Why use Web Unblocker instead of a browser plugin?

Because the work moves off your machine. Proxy selection, fingerprinting, rendering and retries all
happen server-side, so there is no browser fleet to run and keep patched.

### Do I still need Puppeteer if I use Web Unblocker?

Not for fetching pages — Web Unblocker renders them itself, and it is not designed to be driven by
your own headless browser. Keep Puppeteer for local work that genuinely needs a browser you control.

### Is handling CAPTCHA legal?

Collecting public data is generally permitted; the target's terms still apply, and reaching
non-public content behind an access control is a different matter. Take legal advice for anything
commercially important.

## Learn more

- [Web Unblocker](https://oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=handle-captcha-puppeteer&groupid=877)
- [Web Unblocker documentation](https://developers.oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=handle-captcha-puppeteer&groupid=877)
- [Pricing](https://oxylabs.io/products/web-unblocker/pricing?utm_source=github&utm_medium=referral&utm_content=handle-captcha-puppeteer&groupid=877)
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=handle-captcha-puppeteer&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=handle-captcha-puppeteer&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.

## Example
```js
const shortio = require("short.io");

let api = new shortio("short.domain.com", 000000, "ZdegKTLwycVBilTxW77hY8Zq4utAn7Xk");
```

- *domain*: The full domain redirected on the short.io service, exemple: short.domain.com.
- *domainId*: The ID of the managed domain, you can get it in the URL of the links panel, exemple: https://app.short.io/users/dashboard/**00000**/links < 00000.
- *api_key*: Your account API Key, you can manage yours here: https://app.short.io/settings/integrations/api-key/ (Only use your private key and do not publish it).
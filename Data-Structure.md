The data is represented as an array of Objects where each Object represents one Identity. Only one Object can be set to active at any one time. At all times the private keys are stored encrypted under a single password. The entire data structure can optionally be stored encrypted.

```
[{
"username":"williamhills",
"activePublicKey":"EOS5eita5L9v9MaKfU8SFB1xhentoqVVAZcEGKGzrgTRX1z9xUJFh",
"activePrivateKey":"8SFB1xhentoqVVAZcEGKGzrgTRX1z5eita5L9v9MaKfU8SFB1xhentoqVVAZcEGKGzrgTRX1z9xUJFh",
"ownerPublicKey":"EOS5eita5L9v9MaKfU8SFB1xhentoqVVAZcEGKGzrgTRX1z9xUJFh",
"ownerPrivateKey":"8SFB1xhentoqVVAZcEGKGzrgTRX1z5eita5L9v9MaKfU8SFB1xhentoqVVAZcEGKGzrgTRX1z9xUJFh",
"avatar": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNkYPhfDwAChwGA60e6k",
"active": true
},
{
"username":"jamesfishes",
"activePublicKey":"EOS1eita5L9v9MaKfU8SFB1xhentoqVVAZcEGKGzrgTRX1z9xUJFh",
"activePrivateKey":"3SFB1xhentoqVVAZcEGKGzrgTRX1z5eita5L9v9MaKfU8SFB1xhentoqVVAZcEGKGzrgTRX1z9xUJFh",
"ownerPublicKey":"EOS1eita5L9v9MaKfU8SFB1xhentoqVVAZcEGKGzrgTRX1z9xUJFh",
"ownerPrivateKey":"3SFB1xhentoqVVAZcEGKGzrgTRX1z5eita5L9v9MaKfU8SFB1xhentoqVVAZcEGKGzrgTRX1z9xUJFh",
"avatar": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNkYPhfDwAChwGA60e6k",
"active": false
}];
```
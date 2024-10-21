You shouldn't need the API while making a bot/client, but here is the documentation just in case. 

# Authentication and registration

## `POST /api/auth/signup`

### Expects

```js
{
    "email": string;
    "password: string;
    "turnstileKey": string;
    "username": string;
}
```

### Notes

- Solving the Cloudflare Turnstile captcha is required to make an account. The site key is `0x4AAAAAAAx2eURQHoIyp8l6`.
- Username must be under 30 chars and must not contain hateful words.
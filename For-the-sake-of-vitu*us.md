This article is documentation how refresh tokens or more specifically Http Only cookies act with C# web API and frontend javascript.

This is written after many hours of trying to solve problem where cookies weren't set with http request. 

I see couple of important nice to know things about secure http only cookies:

## 1) If it is expired, it isn't sent to client

This one is not set in client and old value is kept (if not null already)
```
      HttpContext.Response.Cookies.Append(RefreshTokenCookieName, string.Empty, //tokens.RefreshToken,
          new CookieOptions
          {
              Expires = DateTime.UtcNow.AddSeconds(-10),  // Note negative value
              Secure = true,
              HttpOnly = true,
              SameSite = SameSiteMode.None    
          });
``` 

This is kept 
```
      HttpContext.Response.Cookies.Append(RefreshTokenCookieName, string.Empty, //tokens.RefreshToken,
          new CookieOptions
          {
              Expires = DateTime.UtcNow.AddSeconds(10),
              Secure = true,
              HttpOnly = true,
              SameSite = SameSiteMode.None    // TODO: Change to Strict in production
          });
```


## 2) Include credentials, just do it

As to not make things easy with documentation and anything, You should also know that credentials must be explicitly be requested as a part of your http request

This does not work
```
        const res = await fetch(`${this.baseUrl}api/authentication/refresh-token/invalidate`, {
            method: "POST"
        });
```

This does work
```
        const res = await fetch(`${this.baseUrl}api/authentication/refresh-token/invalidate`, {
            method: "POST",
            credentials: "include",  // Note credentials included
        });
```

## 3) Delete Cookies does not work

I don't know why, but Delete() on cookies does not work

This does not work
```
HttpContext.Response.Cookies.Delete(RefreshTokenCookieName);
```

Overwriting does work as in section 1)
```
   HttpContext.Response.Cookies.Append(RefreshTokenCookieName, string.Empty, //tokens.RefreshToken,
          new CookieOptions
          {
              Expires = DateTime.UtcNow.AddSeconds(10),
              Secure = true,
              HttpOnly = true,
              SameSite = SameSiteMode.None    // TODO: Change to Strict in production
          });
```
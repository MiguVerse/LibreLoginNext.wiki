Mojang API has a rate limit of about **600 requests per 10 minutes, per IP**.

If the plugin hits this limit, it will attempt to get the user data from a separate list of APIs. These APIs may have different rate limits and reliability, but as fallback they should help reduce the chance of hitting Mojang's limit.

The APIs used are (in order):
- https://api.mojang.com
- https://playerdb.co/
- https://api.minetools.eu
- https://api.ashcon.app (This API is less reliable and may not always be available or at least it was, its why it's last on the list)
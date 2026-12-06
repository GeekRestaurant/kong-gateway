# Kong Gateway (Grazia / Geek Restaurant)

Kong CE 3.9 in DB-less mode. It is the single front door for the kiosk, cashier POS, kitchen display and order status display. Apps call Kong on port 8000 and never call the backend or ERPNext directly.

## Files

- `kong.yml`: services, routes and plugins
- `docker-compose.yml`: runs Kong and the restaurant backend
- `docs/KONG-ROUTES.pdf`: route inventory

## Routes

| Path | Methods | Used by |
|---|---|---|
| /api/v1/menu | GET | Kiosk |
| /api/v1/orders | GET, POST, PATCH | Kiosk, Cashier, Kitchen |
| /api/v1/kitchen | GET | Kitchen Display |
| /api/v1/display | GET | Order Status Display |
| /api/v1/health | GET | Anyone |

Plugins: CORS (all origins, headers include X-Staff-Key and X-Staff-Name) and rate limiting (600 requests per minute).
Staff keys are checked by the backend, not by Kong. Kong passes the X-Staff-Key header through.

## Ports

- 8000: Kong proxy (apps use this)
- 8001: Kong admin, localhost only
- 3001: backend, behind Kong

## Prerequisites

Docker Desktop running, ERPNext reachable on port 8080, and the backend project at `../restaurant-backend` with its own `.env` file (not in Git).

## Start

```bash
docker run --rm -v "$PWD/kong.yml:/kong.yml" -e KONG_DATABASE=off kong:3.9 kong config parse /kong.yml
docker compose up -d --build
```

## Stop

```bash
docker compose down
```

## Test

```bash
curl http://localhost:8000/api/v1/health
curl http://localhost:8000/api/v1/menu
```

## Troubleshooting

- `no Route matched with those values`: Kong reads kong.yml only at start. Run `docker compose restart kong`.
- Browser CORS error: check that the request header is listed in the cors plugin in kong.yml.
- Other laptops cannot connect: allow inbound TCP 8000 in Windows Firewall, set the Wi-Fi network to Private, and use the laptop's Wi-Fi IPv4 address.
- Menu fails or `502`: ERPNext is not running. Check `curl http://localhost:8080/api/method/ping`.

## Security notes

Do not commit `.env` files or API keys. CORS allows all origins and traffic is plain HTTP, which is acceptable only for the LAN demo.

# woocommerce_viptechnology

Integracja z Allegro REST API dla sklepu WooCommerce viptechnology.pl
hostowanego na MyDevil. Realizowana jako wtyczka WordPress, używa
WP-Cron do synchronizacji ofert i pobierania zamówień. Niezależna
od pozostałych integracji VIPTechnology (stock-sync, OMS) —
te działają pod aplikacją `ratatosk`.

User-Agent: `woocommerce_viptechnology/1.0 (+https://github.com/T00MANY/woocommerce_viptechnology)`

## Flow

Wtyczka pobiera zdarzenia zamówień z Allegro co minutę, mapuje je
na zamówienia WooCommerce, aktualizuje statusy i numery przesyłek
po wysyłce, pobiera zwroty i raz na godzinę synchronizuje stany
i ceny ofert na podstawie produktów WooCommerce.

## Triggery (WP-Cron)

- co 1 min — pobieranie nowych zdarzeń zamówień
- co 30 min — pobieranie zwrotów / refundów
- co 60 min — synchronizacja ofert (stock, cena, publikacja)
- raz dziennie — pobranie nowych pozycji z katalogu Allegro (CSV)

## Endpointy Allegro REST API

Zamówienia:

- `GET /order/events` — strumień zdarzeń zamówień
- `GET /order/checkout-forms/{id}` — szczegóły zamówienia
- `GET /order/checkout-forms/{id}/shipments`
- `POST /order/checkout-forms/{id}/shipments` — dodanie trackingu
- `PUT /order/checkout-forms/{id}/fulfillment` — status realizacji
- `GET /order/checkout-forms/{id}/invoices`
- `POST /order/checkout-forms/{id}/invoices`
- `PUT /order/checkout-forms/{id}/invoices/{invoiceId}/file` — PDF
- `GET /order/carriers` — lista kurierów

Oferty / sprzedaż:

- `GET /sale/offers` — lista ofert (paginacja)
- `PUT /sale/product-offers/{offerId}` — aktualizacja oferty
- `PUT /sale/offer-quantity-change-commands/{commandId}` — stock
- `PUT /sale/offer-price-change-commands/{commandId}` — ceny
- `PUT /sale/offer-publication-commands/{commandId}` — publikacja
- `GET /sale/offers/{offerId}/rating` — oceny

Pricing:

- `GET /sale/price-automation/rules`
- `PUT /sale/price-automation/offers/{offerId}/rules`
- `POST /sale/offer-price-automation-commands`

Płatności:

- `GET /payments/refunds` — zwroty / refundy

## Autoryzacja

OAuth2 (authorization code). Tokeny przechowywane w opcjach
WordPressa (`wp_options`), redirect URI:
`admin-post.php?action=allegro_oauth_callback`. Refresh tokenu
automatyczny przy każdym żądaniu, gdy access token wygasa.

## Kontakt

ok@viptechnology.pl

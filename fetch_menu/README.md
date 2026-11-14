# FoodApp Partner API — Fetch Menu v2

**Verzija dokumenta:** 1.0 (2026-11-14)
**Kompatibilnost:** GloriaFood Fetch Menu API v2
**Namjena:** partnerski sustavi (call centar, POS, ERP) koji preuzimaju jelovnik restorana s FoodApp platforme
**Povezano:** narudžbe (push, poll, prihvat) su u [accepted_orders/README.md](../accepted_orders/README.md); ID-jevi iz jelovnika su `type_id` u stavkama narudžbe.

---

## 1. Ukratko

Jedan poziv vraća cijeli trenutni jelovnik jednog restorana: kategorije, jela, veličine i grupe opcija. Oblik odgovora je GloriaFood Fetch Menu v2. Sustav koji danas čita GloriaFood jelovnik mijenja samo URL.

```text
GloriaFood:  GET https://pos.globalfoodsoft.com/pos/menu
FoodApp:     GET https://api.foodapp.hr/pos/menu
```

## 2. Zahtjev

```http
GET https://api.foodapp.hr/pos/menu
Authorization: <menu key>
Glf-Api-Version: 2
Accept: application/json
```

| Header | Obavezno | Opis |
|---|---|---|
| `Authorization` | da | menu key restorana, bez prefiksa (`Bearer` se ne piše). Za restorane preseljene s GloriaFooda: **isti ključ** kao na GloriaFoodu. |
| `Glf-Api-Version` | da | `2` |
| `Accept` | ne | `application/json`; XML nije podržan |

Ključ je vezan uz jedan restoran, pa restoran u zahtjevu ne navodite.

## 3. Odgovori i greške

| Status | Kada | Tijelo |
|---|---|---|
| 200 | uspjeh | jelovnik (§4) |
| 401 | nema `Authorization`, ključ nije ispravan ili je ugašen | `{"error": {"code": "unauthorized", ...}}` |
| 400 | `Glf-Api-Version` nije `2` | `{"error": {"code": "unsupported_api_version", ...}}` |
| 406 | `Accept` traži `application/xml` | `{"error": {"code": "not_acceptable", ...}}` |
| 429 | više od 30 zahtjeva u minuti | poruka o ograničenju; ponovite nakon minute |
| 500 | greška na našoj strani | `{"error": {...}}`; ponovite kasnije |

Provjere idu redom: ključ, pa verzija, pa `Accept`. Bez ispravnog ključa dobivate 401 bez obzira na ostale headere.

Odgovor nosi `Cache-Control: no-cache`: jelovnik se mijenja uživo, pa spremljenu kopiju koristite samo uz ponovni dohvat.

## 4. Jelovnik — polja

Nazivi i tipovi polja su GloriaFood v2. Polja označena „uvijek" postoje radi kompatibilnosti i imaju fiksnu vrijednost.

### 4.1 Jelovnik (vrh odgovora)

| Polje | Tip | Opis |
|---|---|---|
| `id` | integer | ID jelovnika; jednak `restaurant_id` (restoran ima jedan jelovnik) |
| `restaurant_id` | integer | ID restorana; isti broj kao `restaurant_id` u narudžbi |
| `currency` | string | `EUR` |
| `categories` | array | kategorije (§4.2), redom kako ih restoran slaže |

### 4.2 Kategorija

| Polje | Tip | Opis |
|---|---|---|
| `id` | integer | ID kategorije |
| `name` | string | naziv |
| `description` | string | opis; `""` kad ga nema |
| `sort` | integer | redni broj za slaganje |
| `items` | array | jela (§4.3) |
| `groups` | array | uvijek `[]` (grupe opcija su na jelu, §4.5) |
| `picture_id` | null | uvijek `null` |
| `active` | boolean | uvijek `true` (vidi §5) |
| `active_begin`, `active_end`, `hidden_until`, `active_exact_from`, `active_exact_until` | null | uvijek `null` |
| `active_days` | integer | uvijek `127` (svi dani) |

### 4.3 Jelo

| Polje | Tip | Opis |
|---|---|---|
| `id` | integer | ID jela; u narudžbi `items[].type_id` |
| `name` | string | naziv |
| `description` | string | opis; `""` kad ga nema |
| `price` | number | cijena jela; kad jelo ima veličine, cijena **zadane** veličine |
| `sort` | integer | redni broj za slaganje |
| `is_out_of_stock` | boolean | `true` = jelo je na jelovniku, ali se trenutno ne može naručiti |
| `tags` | array of string | oznake iz GloriaFood popisa: `HOT`, `VEGETARIAN`, `VEGAN`, `GLUTEN_FREE`, `HALAL`, `NUT_FREE`, `DAIRY_FREE`, `RAW`; `[]` kad ih nema |
| `sizes` | array | veličine (§4.4); `[]` kad jelo nema veličina |
| `groups` | array | grupe opcija (§4.5) |
| `tax_category_id`, `ingredients`, `additives` | null | uvijek `null` |
| `hide_instructions` | boolean | uvijek `false` |
| `active` i ostala polja vidljivosti | | kao kod kategorije (§4.2) |

Polje `extras` FoodApp ne šalje.

### 4.4 Veličina

| Polje | Tip | Opis |
|---|---|---|
| `id` | integer | ID veličine; u narudžbi `options[].type_id` opcije `type: "size"` |
| `name` | string | naziv (npr. `Velika (45cm)`) |
| `price` | number | **razlika** prema `price` jela, ne apsolutna cijena; zadana veličina ima `0`, manja može biti negativna |
| `default` | boolean | `true` za zadanu veličinu (točno jedna) |
| `groups` | array | uvijek `[]`; grupe vezane uz veličinu dolaze na jelu (§4.5) |

Primjer: jelo `price` 12.00, veličine `Mala` `-3.00` i `Velika` `0` (zadana) → mala košta 9.00, velika 12.00.

### 4.5 Grupa opcija

| Polje | Tip | Opis |
|---|---|---|
| `id` | integer | ID grupe |
| `name` | string | naziv |
| `required` | boolean | kupac mora odabrati barem jednu opciju |
| `force_min`, `force_max` | integer | najmanji i najveći broj odabira |
| `allow_quantity` | boolean | ista opcija smije se odabrati više puta |
| `sort` | integer | redni broj za slaganje |
| `options` | array | opcije (§4.6) |

### 4.6 Opcija

| Polje | Tip | Opis |
|---|---|---|
| `id` | integer | ID opcije; u narudžbi `options[].type_id` opcije `type: "option"` |
| `name` | string | naziv |
| `price` | number | doplata za opciju (može biti `0`) |
| `default` | boolean | unaprijed odabrana |
| `sort` | integer | redni broj za slaganje |
| `is_out_of_stock` | boolean | opcija je vidljiva, ali se trenutno ne može odabrati |

## 5. Što jelovnik sadrži

- Odgovor je jelovnik **u trenutku dohvata**, onakav kakav kupac vidi na webu restorana.
- Sakrivene i obrisane kategorije, jela i opcije ne dolaze. Jelo ili kategorija s ograničenim vremenom dostupnosti dolazi samo dok je dostupno. Zato je `active` uvijek `true`, a polja vremena vidljivosti `null`.
- Kategorija bez ijednog vidljivog jela ne dolazi.
- Rasprodano jelo ili opcija dolazi s `is_out_of_stock: true`.
- Cijene su s uključenim PDV-om.

## 6. ID-jevi

- `item.id` = `items[].type_id` u narudžbi; `size.id` i `option.id` = `options[].type_id`.
- ID-jevi su FoodApp ID-jevi i **razlikuju se od GloriaFood ID-jeva**. Ako mapirate po ID-u, nakon prelaska ponovo dohvatite jelovnik. Mapiranje po nazivu radi bez promjena.
- ID-jevi su **stabilni**: preimenovanje ili promjena cijene ne mijenja ID. Novo jelo dobiva novi ID. Obrisano jelo nestaje iz odgovora, a njegov ID se nikad ne dodjeljuje drugom jelu.

## 7. Koliko često dohvaćati

Restoran sam uređuje jelovnik (cijene, rasprodano, nova jela). Preporuka: dohvat jednom dnevno i na zahtjev, npr. kad narudžba sadrži `type_id` koji ne poznajete. Ne češće od svakih 5 minuta; ograničenje je 30 zahtjeva u minuti.

## 8. Primjer (skraćeno, ID-jevi i cijene ilustrativni)

```http
GET https://api.foodapp.hr/pos/menu
Authorization: <menu key>
Glf-Api-Version: 2
Accept: application/json
```

```json
{
  "id": 1042,
  "restaurant_id": 1042,
  "currency": "EUR",
  "categories": [
    {
      "id": 5011,
      "name": "Pizze",
      "description": "",
      "sort": 1,
      "active": true,
      "active_begin": null,
      "active_end": null,
      "active_days": 127,
      "hidden_until": null,
      "active_exact_from": null,
      "active_exact_until": null,
      "picture_id": null,
      "groups": [],
      "items": [
        {
          "id": 20131,
          "name": "Vegetariana",
          "description": "rajčica, sir, povrće",
          "price": 12.0,
          "sort": 3,
          "tax_category_id": null,
          "tags": ["VEGETARIAN"],
          "ingredients": null,
          "additives": null,
          "is_out_of_stock": false,
          "hide_instructions": false,
          "active": true,
          "active_begin": null,
          "active_end": null,
          "active_days": 127,
          "hidden_until": null,
          "active_exact_from": null,
          "active_exact_until": null,
          "sizes": [
            { "id": 30050, "name": "Mala (32cm)", "price": -3.0, "default": false, "groups": [] },
            { "id": 30051, "name": "Velika (45cm)", "price": 0, "default": true, "groups": [] }
          ],
          "groups": [
            {
              "id": 7001,
              "name": "Dodaci",
              "required": false,
              "allow_quantity": false,
              "force_min": 0,
              "force_max": 3,
              "sort": 1,
              "options": [
                { "id": 9001, "name": "Extra sir", "price": 1.5, "default": false, "sort": 1, "is_out_of_stock": false }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

## 9. Razlike u odnosu na GloriaFood

| Tema | GloriaFood | FoodApp |
|---|---|---|
| URL | `pos.globalfoodsoft.com/pos/menu` | `api.foodapp.hr/pos/menu` |
| Ključ (`Authorization`) | GF menu key | za preseljene restorane isti ključ |
| ID-jevi | GF ID-jevi | FoodApp ID-jevi (drugi brojevi, stabilni) |
| Vidljivost (`active_*`, `hidden_until`) | vremena vidljivosti | jelovnik u trenutku dohvata; polja fiksna (§5) |
| `picture_id`, `tax_category_id`, `ingredients`, `additives` | vrijednosti | `null` |
| `extras` | postoji | ne šalje se |
| Grupe na kategoriji i veličini | moguće | uvijek `[]`, grupe su na jelu |

## 10. Kontakt

Tehnička podrška za integraciju: **Ivan Milićević, FoodApp** — ivan@foodapp.hr · +385 91 444 1343

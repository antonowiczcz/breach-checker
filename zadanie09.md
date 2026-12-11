3.1
{
  "found": true
}
 czas: 0.028407s

 # HELP log_attempts_total Liczba sprawdzonych hashy
# TYPE log_attempts_total counter
log_attempts_total{found="false"} 2.0
log_attempts_total{found="true"} 1.0

## Dlaczego etykietą licznika jest tylko found, a nie hash_prefix:
Etykietą jest tylko found, a nie hash_prefix ze względu na prywatność, by nie ujawniać w metrykach fragmentów haseł. Z racji tego, że found ma tylko wartości true oraz false to jesteśmy w stanie na wykresie zobaczyć logiczny wykres, czego nie dały by nam hash_prefix. Po wykonaniu docker compose up -d --build log licznik się zeruje, bo jest trzymany tylko w pamięci RAM kontenera i po jego przebudowaniu zaczyna liczyć od zera.

## Dlaczego test dymny sprawdza log usługi log, skoro odpowiedź dla użytkownika i tak przychodzi z backendu:
Backend celowo ignoruje błędy komunikacji z usługą log, więc nawet przy jej awarii użytkownik i tak otrzyma poprawną odpowiedź. Sprawdzenie logów kontenera log w teście dymnym daje pewność, że usługa log faktycznie działa i odbiera zapytania z backendu.

## Cache
### Wyniki `curl`:
1. Przed dodaniem do bazy (`cache=miss`):
{
  "found": false
}
 czas: 0.016670s

2. Po `INSERT` do bazy (`cache=hit`):
{
  "found": false
}
 czas: 0.009224s

3. Po usunięciu klucza z Redisa (`DEL`, `cache=miss`):
{
  "found": true
}
 czas: 0.018203s

4. Po zatrzymaniu Redisa (`cache=niedostępny`):
{
  "found": true
}
 czas: 3.999274s

### `TTL` i `DEL`:
TTL: 292
DEL: 1

### Linie `check: hash=...`:
backend-1  | check: hash=bc454... cache=miss
backend-1  | check: hash=bc454... cache=hit
backend-1  | check: hash=bc454... cache=miss
backend-1  | check: hash=bc454... cache=niedostępny

### Odpowiedź:
Backend zwracał false, bo zapisał ten wynik w Redisie na 300 sekund i przy kolejnym zapytaniu czytał go z pamięci cache, zamiast sprawdzać bazę. Można to naprawić, usuwając stary wpis z Redisa przy dodaniu nowego hasła do bazy, albo skracając czas życia wpisu (TTL). Gdyby w find_cached nie było except redis.RedisError, zatrzymanie Redisa wywołałoby błąd i backend zwróciłby kod 500 zamiast odpowiedzi z bazy.

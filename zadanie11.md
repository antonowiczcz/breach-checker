## 1. Zasoby i OOMKilled

### Wynik `docker stats` (pięć komponentów `k8s_...`)
```text
k8s_db_db-9c8d7b548-556f2_default_4747ccd5-3373-402e-8429-afc63aa3b319_0 19.95MiB / 15.43GiB
k8s_backend_backend-6486f476f-p6mdw_default_305d8a59-07b3-4b7f-818e-d084acf177ef_0 71MiB / 15.43GiB
k8s_log_log-67686c447d-qm9dp_default_762ba89f-69df-4558-98d3-38ce884af456_0 31.63MiB / 15.43GiB
k8s_redis_redis-64b9d7575c-64v6g_default_411edc56-25ec-49cf-964e-d23f29a4746b_0 5.941MiB / 15.43GiB
k8s_frontend_frontend-58c86c6476-7mcqh_default_9904f380-11a2-4fec-bcfd-5113b40e56bc_0 13.88MiB / 15.43GiB
```

### Status Podów `log` z limitem `16Mi`
```text
NAME                   READY   STATUS      RESTARTS      AGE
log-54b67dd856-blt45   0/1     OOMKilled   1 (14s ago)   15s
```

### Sekcja `Last State` z `kubectl describe pod -l app=log`
```text
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
      Started:      Fri, 18 Dec 2026 14:29:24 +0100
      Finished:     Fri, 18 Dec 2026 14:29:25 +0100
```

### Wynik sprawdzenia hasła
```text
{"found":true}
```

### Odpowiedź
Requests to minimalne zasoby gwarantowane Podowi, a limits to maksimum, którego kontener nie może przekroczyć. Kod 137 oznacza, że system zabił kontener za przekroczenie limitu pamięci (OOMKilled). Gdy przekroczony jest limit procesora, kontener nie pada, tylko jest spowalniany. Strona działała mimo awarii log, bo backend ignoruje błędy połączenia z log i normalnie odpowiada użytkownikowi.


## 2. Sondy dla log i bazy

### Linie `Liveness:` i `Readiness:` z `kubectl describe pod -l app=db`
```text
    Liveness:   tcp-socket :5432 delay=0s timeout=1s period=10s #success=1 #failure=3
    Readiness:  exec [sh -c pg_isready -h localhost -U "$POSTGRES_USER" -d "$POSTGRES_DB"] delay=0s timeout=3s period=5s #success=1 #failure=3
```

### Wynik `kubectl get pods` w trakcie startu
```text
NAME                        READY   STATUS    RESTARTS   AGE
backend-64b54dfd88-6xmdp    0/1     Running   0          6s
backend-64b54dfd88-l4f2d    0/1     Running   0          6s
db-55fb66d565-29k7k         0/1     Running   0          6s
frontend-797884f4d4-v4fr8   1/1     Running   0          6s
log-6447d66969-rp8l4        1/1     Running   0          6s
redis-c68c7bc56-5j6rv       1/1     Running   0          6s
```
```text
NAME                        READY   STATUS    RESTARTS     AGE
backend-64b54dfd88-6xmdp    1/1     Running   1 (7s ago)   12s
backend-64b54dfd88-l4f2d    1/1     Running   1 (6s ago)   12s
db-55fb66d565-29k7k         1/1     Running   0            12s
frontend-797884f4d4-v4fr8   1/1     Running   0            12s
log-6447d66969-rp8l4        1/1     Running   0            12s
redis-c68c7bc56-5j6rv       1/1     Running   0            12s
```

### Wynik `count(*)` i sprawdzenie skrótu `bc45408273d7e1914b741c3407b0b559764f7876`
```text
 count 
-------
    89
(1 row)

{"found":false}
```

### Odpowiedź
Sonda readiness bazy steruje tylko ruchem w Service, a nie kolejnością startu Podów, więc backend uruchomił się przed bazą i zrestartował z braku połączenia. Dane zniknęły, bo kubectl delete -f k8s/ usunęło też sam obiekt PVC pgdata z pliku k8s/db.yaml wraz z dyskiem. Można je chronić, trzymając PVC w osobnym pliku poza k8s/ albo ustawiając politykę Retain zamiast Delete.


## 3. ConfigMap a działające Pody

### Wynik `printenv LOG_URL` przed i po `rollout restart`
```text
# Przed rollout restart:
http://log:5001/log

# Po rollout restart:
http://log:5999/log
```

### Wynik `curl` z czasem
```text
{"found":false}
 czas: 1.018410s
```

### Linia z logów backendu
```text
[pod/backend-58f7944f66-4z9vc/backend] log: usługa niedostępna - odpowiadam bez zapisu próby
```

### Odpowiedź
Po samym apply ConfigMap backend miał starą wartość, bo zmienne środowiskowe są wczytywane tylko przy starcie Poda. Polecenie rollout restart nie zmienia obrazu, tylko wymusza nową rewizję we wzorze Poda, dzięki czemu powstają nowe Pody z aktualnym ConfigMapem. Odpowiedź trwała sekundę dłużej, bo połączenie na błędny port 5999 wisiało aż do wygaśnięcia timeout=1 w requests.post.

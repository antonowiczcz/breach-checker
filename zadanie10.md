## 1. Utwardzenie backendu i usługi log

### Stan Podów backendu w trakcie pierwszej próby (`kubectl get pods -l app=backend`)
```text
NAME                      READY   STATUS   RESTARTS      AGE
backend-fd448cb59-7tn8q   0/1     Error    3 (36s ago)   50s
backend-fd448cb59-svtz7   0/1     Error    3 (38s ago)   51s
```

### Linia z błędem z logów nowego Poda (`kubectl logs backend-fd448cb59-7tn8q`)
```text
FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']
```

### Wyniki `kubectl exec`

```text
$ kubectl exec deploy/backend -- id
uid=999(appuser) gid=999(appuser) groups=999(appuser)

$ kubectl exec deploy/backend -- touch /etc/test
touch: cannot touch '/etc/test': Read-only file system
command terminated with exit code 1

$ kubectl exec deploy/backend -- touch /tmp/test
(brak błędu, kod wyjścia 0)

$ kubectl exec deploy/backend -- grep CapEff /proc/1/status
CapEff:	0000000000000000

$ kubectl exec deploy/log -- touch /app/test
touch: cannot touch '/app/test': Read-only file system
command terminated with exit code 1
```

### Odpowiedź
W manifeście Kubernetesa read_only: true odpowiada readOnlyRootFilesystem: true, security_opt: no-new-privileges:true odpowiada allowPrivilegeEscalation: false, cap_drop: ALL odpowiada capabilities z drop: ALL, a tmpfs: /tmp odpowiada volumeMounts i wolumenowi emptyDir z medium: Memory. Strona działała mimo błędu nowego Poda, bo Deployment nie usuwa starych działających Podów, dopóki nowy nie uruchomi się poprawnie. CapEff: 0000000000000000 oznacza, że proces nie ma żadnych uprawnień jądra Linuxa.



## 2. Dane w emptyDir i cache

### Wyniki curl, INSERT, DEL i count(*)
```text
# 1. Sprawdzenie przed INSERT
{"found":false}

# INSERT do bazy
INSERT 0 1

# DEL z Redisa (1)
1

# 2. Sprawdzenie po INSERT i DEL
{"found":true}

# 3. Sprawdzenie po usunięciu Poda bazy (kubectl delete pod -l app=db)
{"found":true}

# SELECT count(*) FROM leaked_hashes;
 count 
-------
    89
(1 row)

# DEL z Redisa (2)
1

# 4. Ostatnie sprawdzenie po DEL
{"found":false}
```

### Linie z logów backendu
```text
[pod/backend-69db88c886-8r6lx/backend] check: hash=bc454... cache=miss
[pod/backend-69db88c886-b25wh/backend] check: hash=bc454... cache=miss
[pod/backend-69db88c886-b25wh/backend] check: hash=bc454... cache=hit
[pod/backend-69db88c886-b25wh/backend] check: hash=bc454... cache=miss
```

### Odpowiedź
Po usunięciu Poda bazy backend nadal odpowiadał true, bo wynik był zapisany w cache w osobnym Podzie Redisa i backend nie pytał nowej bazy. Dane bazy zniknęły razem ze starym Podem, ponieważ katalog Postgresa był w wolumenie emptyDir, więc w nowym Podzie był pusty i skrypt init.sql wykonał się ponownie od zera. W Docker Compose nazwany wolumen pgdata przetrwałby docker compose down i up, więc dodany skrót zostałby w bazie, a init.sql nie uruchomiłby się ponownie.


## 3. Skalowanie i awaria usługi log

### Wynik `nslookup backend`
```text
Server:		10.96.0.10
Address:	10.96.0.10:53

Name:	backend.default.svc.cluster.local
Address: 10.105.218.32
```

### Linie logów z nazwami trzech różnych Podów
```text
[pod/backend-69db88c886-8r6lx/backend] check: hash=bc454... cache=hit
[pod/backend-69db88c886-b25wh/backend] check: hash=bc454... cache=hit
[pod/backend-69db88c886-p8vlh/backend] check: hash=bc454... cache=hit
```

### Liczba Podów po `kubectl apply -f k8s/backend.yaml`
```text
NAME                       READY   STATUS    RESTARTS   AGE
backend-69db88c886-8r6lx   1/1     Running   0          20m
backend-69db88c886-b25wh   1/1     Running   0          20m
```
Liczba Podów: 2.

### Wynik `curl` przy zatrzymanym `log` (`replicas: 0`)
```text
{"found":false}
 czas: 0.022583s
```

### Odpowiedź
Polecenie nslookup backend w Kubernetesie zwraca jeden adres IP obiektu Service, a w Compose zwracało trzy osobne adresy kontenerów. Frontendu nie trzeba restartować, bo łączy się ze stałym adresem Service, a nowe Pody są do niego dopinane automatycznie. Polecenie apply przywróciło 2 repliki, bo to manifest k8s/backend.yaml jest źródłem prawdy o stanie pożądanym. Przy zatrzymanym log nazwa nie zniknęła z DNS klastra (Service nadal istniał, tylko bez Podów), więc połączenie było od razu odrzucane zamiast czekać na timeout jak w Compose.

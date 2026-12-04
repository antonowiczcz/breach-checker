https://github.com/antonowiczcz/breach-checker/actions/runs/47322968802
 > [lint 5/5] RUN htmlhint index.html:
0.148 
0.157    /site/index.html
0.157       L14 |        <h1>Breach Checker
0.157                    ^ Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 14. (tag-pair)
0.157 
0.159 Scanned 1 files, found 1 errors in 1 files (11 ms)

https://github.com/antonowiczcz/breach-checker/actions/runs/47323799632


Gunicorn zmiana:
failed
https://github.com/antonowiczcz/breach-checker/actions/runs/47325160337
dobry:
https://github.com/antonowiczcz/breach-checker/actions/runs/47326087490
po nieudanym uruchomieniu verify tag latest backendu dalej pokazywal wczensniejeszy dzialajacy obraz. Chroni to przed pobraniem zepsutej wersji aplikacji

pull działa,bo pakiet jest publiczny i zezwala każdemu na odczyt, a push nie, ponieważ wymaga to uwierzytelnienia. 
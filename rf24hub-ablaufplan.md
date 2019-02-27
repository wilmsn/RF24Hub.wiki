# Neue Eingabe via telnet (Abfrage Sensor)
1. Eingabe via "set/setlast sensor <A> <Wert>
1. Daten werden mit "orderno" 0 in den orderBuffer geschrieben
1. Bei "set" hier ende sonst weiter
1. Übernahme der Daten (ggf. Teilmenge) in die orderQueue
1. Zuweisung einer "orderno" für die relevanten Datensätze in orderBuffer und orderQueue

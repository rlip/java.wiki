topic - temat jak gps_signal

każdy topic może mieć ileśtam partycji

w każdej partycji są wiadomości mające swój topic

wiadomości są tom określony czas, np 2 tygodnie, nie można ich modyfikować

-----------------------------

bokers - to serwery, mają id - integer

topic rozkłada się na brokery w taki sposób że partycje są w różnych borkerach (chyba że jest za mało serwerów)

-----------------------------

replication (factor) - ustawia się na ile borkerów mają się bacupować partycje

jest tylko 1 brocker, który jest liderem i może otrzymywać i przekazywać dane dla jednej partycji, a wszystkie pozostałe ISR (in-sync replica) tylko się synchronizują

Jak Leader się zepsuje to jeden z ISR zostaje nowym leaderem, a jak poprzedni leader wstanie to próbuje zostać liderem z powrotem

-----------------------------
producers - zapisują dane do topiców, automatycznie wiedzą do jakiego brokera i partycji zapisać, nie trzeba tego ustawiać






# sed Befehl

## Was ist sed?
+ ist zum bearbeiten von Dateien mit Regex
+ im gegensatz zu `grep` kann nicht nur gesucht sondern, gesucht und gleichzeitig ersetzt werden.

## Quellen/Liteartur

+ [sed-tutorium tiefergehend/besser](https://tty1.net/sed-tutorium/sec-erste-schritte.html)
+ [ubuntuusers wiki](https://wiki.ubuntuusers.de/sed/)

## Bsp Eingaben

|Befehl|Bedeutung|
|-----|-----|
|sed 's **/**`zuersetzen`**/**`neu`**/** g' **-i** `textinput`| ersetzt alle Worte `zuersetzen` in `textinput` durch `neu` |
|sed 's **!**`/home/anton/`**!**`/home/berta/`**!**' `textinput`|das Zeichen **!** kann beliebig ausgetauscht werden. Default ist das zeichen **/**|
|sed `regex` `textinput`| wendet `regex` auf `textinput` an und gibt aber alle auf stdout aus. Ist also ideal zum testen was passiert. Noch besser ist aber nächstes.|
|sed **-n** 's/`ers`/`neu`/g**p**' `textinput`|zeigt nur die Zeilen auf der stdout an, die von ersetzung betroffen sind.|
|sed '**1,4**s/`ers`/`neu`/' `textinput`| wendet Ersetzung auf 1e 4 zeilen an. wird als **Adressen** bezeichnet Siehe [tty](https://tty1.net/sed-tutorium/sec-erste-schritte.html)|

## Aufgabe HW0

Verwenden Sie den Befehl `sed` um in der README.md in der ersten Zeile das Wort **template** durch Ihre **Gruppennummer** zu ersetzen.

```
sed '1s/template/3/' -i README.md
```


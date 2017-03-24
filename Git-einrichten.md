# Git einrichten

## Generierung des SSH-Keys und Eintragung dessen auf ihrem Github Profil
* [Anleitung gitHub](https://help.github.com/articles/connecting-to-github-with-ssh/)


## Vorbereiten der Git-shell auf **Windows** um SSH zu verwenden
* fals nicht konfiguriert nach [github Auto-launchning](https://help.github.com/articles/working-with-ssh-key-passphrases/) ist folgendes händisch einzugeben um ssh verwenden zu können.

1. ssh-agent starten
    ```
    eval $(ssh-agent -s)
    ```

2. hinzufügen von ssh-private-key zu ssh-agent
    ```
    ssh-add ~/.ssh/id_rsa
    ```

3. nun kann z.B. folgendes ausgeführt werden(Bsp!!):
    ```
    git clone git@github.com:redscarwolf/syso-ss17-grp3.git
    ```
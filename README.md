set bureau to POSIX path of (path to desktop folder)
set fichier to bureau & "MonApp/index.html"
set donnees to bureau & "MonApp/donnees"
do shell script "open -na 'Google Chrome' --args --user-data-dir=" & quoted form of donnees & " --no-first-run --app=" & quoted form of ("file://" & fichier)

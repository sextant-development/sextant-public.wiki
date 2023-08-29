# General Information

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-794b38c7-7fff-4f67-607e-bb353b874889"><div dir="ltr" style="margin-left:0pt;" align="left">

Auth-Level | User-Group | Plattforms
-- | -- | --
1 | Schüler | Mobile & Web
2 | Lehrkräfte (LK) | Web
3 | Schulleitung (alternativ: Datenschutzbeauftragter)  (SL) | Web
4 | Systembetreuer (SB) | Web

</div></b><!--EndFragment-->
</body>
</html>


* Alle requests “x-www-form-urlencoded” (in Header angegeben als ‘Content-Type’)
* Authorisierungen immer mit “Bearer Token”: Keyword Bearer mit Leerzeichen vor Token. Beispiel: `'Authorization': 'Bearer refreshToken'`
Bearer Token wird im Header als Key-Value Feld mit Key “Authorization” angegeben.

# Login User
GET `/api/auth/login`

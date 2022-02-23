Voordat dit project gerund kan worden op je eigen machine, zul je een aantal stappen moeten doorlopen.  
Deze handelingen zijn op deze pagina vermeld. 

## Afhankelijkheden installeren
Start met het openen van een Powershell/Terminal venster in de map waar je de Repository naartoe gecloned hebt.  
Run vervolgens deze command:
`python Inspannings-AI.py`

Indien de foutmelding komt dat python niet gevonden kan worden, doorloop voor Windows deze stappen:
```
To add Python to the Windows Path, follow these steps:
1. Start the Run box and enter sysdm.cpl
2. In the System Properties window go to the Advanced tab and 
   click the Environment Variables button
3. In the System variable window, find the Path variable and 
   click Edit
4. Position your cursor at the end of the Variable value line 
   and add the path to the python.exe file, preceeded with 
   the semicolon character (;)
```

> Als het voorkomt dat Windows vraagt om de Python app te installeren, moet je dit laten gebeuren.  
> Dit is omdat de nieuwe Windows 11 "_Windows Terminal_" app gebruikt wordt, welke de Python 3.10 app nodig heeft. 

## Het project openen
Om te starten met het project en de huidige voortgang te zien, open een terminal (PowerShell) venster naar keuze en  
navigeer naar de map waar je de Repository naartoe gecloned hebt.  
Run dan deze command: `python main.py`
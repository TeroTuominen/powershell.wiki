```
# Haetaan aktiiviset käyttäjätunnukset, jotka eivät ole palvelutunnuksia

# Muuttujat, näiden avulla määritellään, mitä haetaan ja mihin tallennetaan
$Base = "CN=Users,DC=sysmaintenance,DC=intra"
$OutputFile = "C:\Users\mika.vainio.adm\Documents\tyontekijat.csv"

# Haetaan tiedot ja tallennetaan ne tiedostoon
$UserAccounts = Get-ADUser -Filter "Enabled -eq 'true'" -SearchBase $Base

# Määritellään uusi työntekijäluokka, SQL -Serveriin siirtoa varten

class Worker
{
    [string]$Etunimi
    [string]$Sukunimi
    } 

# Luodaan tyhjä vektori olioiden tallentamiseen
$Results = @()

# Luetaan silmukassa kaikki käyttäjätilitiedot
foreach ($UserAccount in $UserAccounts)
{
    $Worker = [Worker]::new()
    $Worker.Etunimi = $UserAccount.GivenName
    $Worker.Sukunimi = $UserAccount.Surname
    $Results = $Results + $Worker
}

#Kun kaikki onluettu, tallennetaan oliot tiedostoon
$Results | Export-Csv -Path $OutPutFile -Delimiter ";" -Encoding Unicode

# Ilmoitetaan, kun kaikki on valmista
write-warning -Message "Käyttäjät tallennettu tiedostoon $OutputFile"
```powershell

```powershell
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
```

Komento `Get-Aduser -Filter *` hakee käyttäjän perustiedot: nimet ja käyttäjätunnukset sekä tilin aktiivisuustiedon. Jos tarvitaan muita tietoja lisätän `-Properties` -parametri. Sillä voi antaa luettelon halutuista omisaisuuksista tyyliin `-Properties 'ominaisuus1', 'ominaisuus2'` Jos halutaan kaikki AD:n tukemat ominaisuudet parametriksi annetaan `-Properties *'. Putkittamalla tulokset `Get-Member`-komennolla saa selville ominaisuuksien nimet. Ne eivät aina ole saman nimisiä, kuin graafisessa käyttöliittymässä.

```powershell
# Haetaan aktiiviset käyttäjätunnukset, jotka eivät ole palvelutunnuksia

# Muuttujat, näiden avulla määritellään, mitä haetaan ja mihin tallennetaan
$Base = "CN=Users,DC=sysmaintenance,DC=intra"
$OutputFile = "C:\Users\mika.vainio.adm\Documents\laajennettutyontekijat.csv"
$AddittionalProperties = 'office', 'officePhone'
# Haetaan tiedot ja tallennetaan ne tiedostoon
$UserAccounts = Get-ADUser -Filter "Enabled -eq 'true'" -Properties $AddittionalProperties -SearchBase $Base

# Määritellään uusi työntekijäluokka, SQL -Serveriin siirtoa varten

class Worker
{
    [string]$Etunimi
    [string]$Sukunimi
    [string]$Tyohuone
    [string]$Puhelin
    } 

# Luodaan tyhjä vektori olioiden tallentamiseen
$Results = @()

# Luetaan silmukassa kaikki käyttäjätilitiedot ja luodaan uusi objekti
foreach ($UserAccount in $UserAccounts)
{
    $Worker = [Worker]::new()
    $Worker.Etunimi = $UserAccount.GivenName
    $Worker.Sukunimi = $UserAccount.Surname
    $Worker.Tyohuone = $UserAccount.Office
    $Worker.Puhelin = $UserAccount.OfficePhone
    #lisätään uusi objekti tulosvektoriin
    $Results = $Results + $Worker
}

#Kun kaikki onluettu, tallennetaan oliot tiedostoon
$Results | Export-Csv -Path $OutPutFile -Delimiter ";" -Encoding Unicode

# Ilmoitetaan, kun kaikki on valmista
write-warning -Message "Käyttäjät tallennettu tiedostoon $OutputFile"
```

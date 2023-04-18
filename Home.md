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
# Käyttäjätilien luominen CSV-tiedostosta

Seuraavan skriptin avulla voi luoda käyttäjätunnuksia CSV-tiedoston perusteella.

```powershell
# Skripti, joka luo käyttäjätunnukset AD:n hakemistoon
# ====================================================

# CSV-tiedosto on tallennettu Documents-hakemistoon
$Polku = "C:\Users\Administrator\Documents\"

# Kysytään CSV-tiedoston nimi
$CsvTiedosto = Read-Host -Prompt "Anna tiedoston nimi"

#Luodaan polku tiedostoon ja luetaan csv-tiedosto objektilistaan
$ListanPolku = $Polku + $CsvTiedosto
$Lista = Import-Csv -Path $ListanPolku -Delimiter ";" -Encoding Default


# Määritellään käyttäjän ensimmäinen salasana
$Salasana = ConvertTo-SecureString -String "Q2werty" -AsPlainText -Force

#Lasketaan objektien lukumäärä
$Määrä = $Lista.Count

$Lista | New-ADUser -AccountPassword $Salasana -Enabled 1 -ChangePasswordAtLogon 1

# Ilmoitetaan ruudulla, kun valmista
write-warning -Message "Luotiin uusia käyttäjiä $Määrä""
```
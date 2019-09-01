## SYNOPSIS
      Repairs the Mobkey Installation

## GETTING STARTED
You will have to change the following code to get it to work at your location.

Change where the location of the good certs.

`
$MobikeyNetworkPath = '\\Networkshare\mobikey\certs'
`

Or at line 75

`
Repair-MobiKey -MobikeyCertsPath '\\Networkshare\mobikey\certs'
`

Remove or comment out the **WhatIf** at about line 40.

`
Remove-Item -Force -WhatIf
`
## EXAMPLE
`
Repair-MobiKey

`


## EXAMPLE Help
`
Get-Help -Online Repair-MobiKey
`
         
## NOTES
      Place additional notes here.

## LINK
### The code is [https://github.com/KnarrStudio/PS-Scripts/blob/master/Repair-MobiKey.ps1](https://github.com/KnarrStudio/PS-Scripts/blob/master/Repair-MobiKey.ps1):



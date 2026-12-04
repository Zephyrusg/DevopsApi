# DevOps Module

Een PowerShell-module voor gestroomlijnde interactie met Azure DevOps werk items, sprints, pull requests en configuratiebeheer.

## Overzicht

De DevOps-module biedt commandlets voor het beheren van Azure DevOps-resources direct vanuit PowerShell, met ondersteuning voor:

- **Werk item management**: User Stories, Tasks, Bugs, Features
- **Sprint management**: Capaciteitsbeheer, dagafmeldingen, sprint item management
- **Pull request beheer**: PR-zoeken, beschrijvingen bijwerken
- **Configuratiebeheer**: Multi-organisatie/project profielen met veilige PAT-opslag
- **User Story context**: Volledige story-informatie inclusief taken, discussie en relaties

## Vereisten

- PowerShell 5.0 of hoger
- Azure CLI (`az`)
- Azure DevOps CLI extensie (`az devops`)
- Geldige Personal Access Token (PAT) voor Azure DevOps met minimale permissions (zie PAT Permissions hieronder)

### Setup Azure CLI

```powershell
# Installeer Azure CLI
# macOS: brew install azure-cli
# Windows: https://aka.ms/installazurecliwindows
# Linux: curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Voeg de DevOps-extensie toe
az extension add --name azure-devops
```

### PAT Permissions

**Minimale vereiste permissions voor deze module:**

| Scope | Permission | Reden |
|-------|-----------|-------|
| **Work Items** | Read & Write | Lezen en bijwerken van User Stories, Tasks, Bugs |
| **Code** | Read | PR-informatie ophalen |

**Stap-voor-stap: Beperkte PAT aanmaken**

1. Ga naar Azure DevOps organisatie → Personal access tokens
   - URL: `https://dev.azure.com/{org}/_usersSettings/tokens`

2. Klik **New Token**

3. Vul in:
   - **Name**: `DevOps-Module-Read-Write`
   - **Organization**: Selecteer je organisatie
   - **Expiration**: Stel expiratie in (bijv. 90 dagen)
   - **Scopes**: Custom defined
     - ✅ **Work Items**: Read & Write
     - ✅ **Code**: Read
   - Laat alles anders **unchecked**

4. Klik **Create** en kopieer het token

5. Voeg het toe aan je configuratie:
```powershell
Add-DevOpsConfig -Name "MYORG-MYPROJECT" `
    -Org "https://dev.azure.com/myorg" `
    -Project "MyProject" `
    -Team "MyTeam" `
    -Me "your.name@example.com" `
    -Pat "YOUR_LIMITED_PAT_TOKEN"
```

**Security Best Practices:**
- Gebruik **nooit** een Full Access token
- Stel **expiratie** in (90 dagen is aanbevolen)
- Wissel tokens **regelmatig** uit
- Bewaar tokens in een **geheime opslag** (niet in code committen)
- Gebruik **verschillende tokens** per omgeving (Dev, Staging, Prod)

## Installatie

### Handmatig

1. Kloon de repository:
```powershell
git clone https://github.com/Zephyrusg/DevopsApi.git
cd DevopsApi
```

2. Voeg het module pad toe aan je PowerShell-profiel:
```powershell
# PowerShell 5.0+
$modulePath = "C:\Git\My\Devops\src"
if ($env:PSModulePath -notlike "*$modulePath*") {
    $env:PSModulePath += ";$modulePath"
}

# Of voeg dit toe aan je profiel
Add-Content $PROFILE @"
`$modulePath = 'C:\Git\My\Devops\src'
if (`$env:PSModulePath -notlike "*`$modulePath*") {
    `$env:PSModulePath += ";`$modulePath"
}
"@
```

3. Importeer de module:
```powershell
Import-Module Devops
```

## Configuratie

### Eerste keer setup

Voeg je eerste DevOps-configuratie toe:

```powershell
Add-DevOpsConfig -Name "MYORG-MYPROJECT" `
    -Org "https://dev.azure.com/myorg" `
    -Project "MyProject" `
    -Team "MyTeam" `
    -Me "your.name@example.com" `
    -Pat "YOUR_PERSONAL_ACCESS_TOKEN"
```

**Parameters:**
- `-Name`: Unieke configuratie-ID (bijvoorbeeld "PROD-MAIN", "DEV-TESTING")
- `-Org`: Azure DevOps organisatie URL
- `-Project`: Projectnaam (geval gevoelig)
- `-Team`: Teamnaam (geval gevoelig)
- `-Me`: Je Azure DevOps e-mailadres of weergavenaam
- `-Pat`: Personal Access Token (veilig opgeslagen)

### Configuraties beheren

```powershell
# Alle configuraties weergeven
Get-DevOpsConfig

# Specifieke configuratie details
Get-DevOpsConfig -Name "MYORG-MYPROJECT"

# Actieve configuratie instellen
Set-DevOpsConfig -Name "MYORG-MYPROJECT"

# PAT bijwerken
Update-DevOpsConfigPAT -Name "MYORG-MYPROJECT" -NewPat "NEW_TOKEN"
```

### Verbinding maken

```powershell
# Verbinding maken met de huidige actieve config
Connect-AzureDevOps

# Verbinding met specifieke organisatie
Connect-AzureDevOps -Org "https://dev.azure.com/myorg"
```

> **Opmerking**: `Connect-AzureDevOps` wordt automatisch aangeroepen bij module-laden.

## Gebruik

### User Stories

#### Ophalen van een User Story met volledige context

```powershell
# Basis User Story ophalen
$story = Get-UserStory -StoryId 4800

# Alle velden weergeven
$story | Format-List

# Taken van de story ophalen
$story.Tasks

# Discussie/opmerkingen weergeven
$story.Discussion

# Gerelateerde werk items (parent, duplicates, enzovoort)
$story.RelatedItems
```

#### User Stories zoeken

```powershell
# User Stories zoeken op tag
Get-OpenUserStoriesByTag -Tag "refactor"

# Specifieke User Story zoeken
Find-UserStory -Title "Login implementatie"
```

#### Nieuwe User Story aanmaken

```powershell
New-WorkItem -Type "User Story" `
    -Title "Login functionaliteit" `
    -Description "Implementeer AAD-login" `
    -AreaPath "MyProject\Security" `
    -IterationPath "MyProject\Sprint 42"
```

#### Werk item status bijwerken

```powershell
# State veranderen
Set-WorkItemState -Id 4800 -State "In Progress"

# Titel bijwerken
Set-WorkItemTitle -Id 4800 -Title "Nieuwe titel"

# Beschrijving bijwerken
Set-WorkItemDescription -Id 4800 -Description "Nieuwe beschrijving"

# Tags toevoegen
Set-WorkItemTag -Id 4800 -Tag "urgent;backend"
```

#### User Story afsluiten

```powershell
# Afsluiten als voltooid
Close-UserStory -Id 4800

# Afsluiten als verwijderd
Close-UserStory -Id 4800 -AsRemoved
```

### Tasks

#### Mijn sprint taken ophalen

```powershell
# Alle taken in mijn huidige sprint
$myTasks = Get-MySprintItems

# Details van een specifieke task
$task = Get-WorkItem -Id 4850

# Resterende uren bijwerken
Set-TaskRemainingHours -Id 4850 -Hours 4.5

# Task afsluiten
Close-Task -Id 4850
```

#### Bugs beheren

```powershell
# Bug aanmaken
New-WorkItem -Type "Bug" `
    -Title "Login crash bij speciale tekens" `
    -Description "Reproduceer: voer '@#$%' in" `
    -Priority 2

# Bug afsluiten
Close-Bug -Id 4851
```

### Sprint beheer

#### Sprint capaciteit

```powershell
# Mijn sprint capaciteit weergeven
Get-MySprintCapacity

# Sprint capaciteit instellen (uren per dag)
Set-MySprintCapacity -CapacityPerDay 6.5

# Sprint capaciteit voor specifieke dag aanpassen
Set-MySprintCapacity -CapacityPerDay 6.5 -Days @("2024-12-16", "2024-12-17")
```

#### Dagafmeldingen

```powershell
# Dagafmelding registreren
Add-SprintDaysOff -Days @("2024-12-23", "2024-12-24", "2024-12-25") `
    -Reason "Vakantie"
```

#### Sprint items

```powershell
# Werk item aan sprint toevoegen
Add-WorkItemToSprint -Id 4800

# Task aan sprint board zetten
Set-TaskSprintBoard -Id 4850 -State "To Do"
```

### Pull Requests

#### Pull Requests zoeken

```powershell
# PR zoeken op ID
Get-PullRequest -Id 1234

# PR-details weergeven
Get-PullRequest -Id 1234 | Format-List
```

#### PR-beschrijving beheren

```powershell
# PR-beschrijving instellen
Set-PullRequestDescription -Id 1234 `
    -Description @"
## Wat

Implementatie van de login-functionaliteit met Azure AD.

## Waarom

Gebruikers kunnen zich aanmelden via hun zakelijke account.

## Hoe testen

1. Voer `npm test` uit
2. Test manueel in development omgeving
"@
```

### Features

```powershell
# Feature ophalen met alle gerelateerde items
$feature = Get-Feature -Id 4700

$feature | Format-List
```

### Werk item management

```powershell
# Werk item details ophalen
$item = Get-WorkItem -Id 4800

# Werk item aanmaken
New-WorkItem -Type "Task" `
    -Title "Code review" `
    -Description "Review PR #1234" `
    -Parent 4800

# Werk item naar sprint board zetten
Set-WorkItemState -Id 4800 -State "Active"
```

## Configuratieopslag

De module slaat configuraties veilig op in JSON-formaat met een gemaskeerde PAT:

```powershell
# Configuratie pad weergeven
Get-DevOpsConfigStorePath

# Alle configuraties exporteren (zonder PATs)
Get-DevOpsConfig
```

**Opslag locatie:**
- Windows: `$env:USERPROFILE\.devops\config.json`
- macOS/Linux: `$env:HOME/.devops/config.json`

## Geavanceerde onderwerpen

### Multi-organisatie workflow

```powershell
# Configuratie 1 voor productie
Set-DevOpsConfig -Name "PROD-MAIN"
$prodStory = Get-UserStory -StoryId 4800

# Naar staging schakelen
Set-DevOpsConfig -Name "STAGING-TEST"
$stagingStory = Get-UserStory -StoryId 4801

# Verbind opnieuw na wisselen
Connect-AzureDevOps
```

### Bulk-operaties

```powershell
# Meerdere taken afsluiten
@(4850, 4851, 4852) | ForEach-Object {
    Close-Task -Id $_
}

# Sprint items voor een Team ophalen en bijwerken
$items = Get-MySprintItems
$items | Where-Object { $_.State -eq "To Do" } | ForEach-Object {
    Set-WorkItemState -Id $_.Id -State "In Progress"
}
```

### Pijplijning met aangepaste filters

```powershell
# User Stories met lage prioriteit ophalen
Get-OpenUserStoriesByTag -Tag "low-priority" | 
    ForEach-Object {
        $story = Get-UserStory -StoryId $_.Id
        $story | Select-Object Id, Title, Priority, StoryPoints
    }
```

## Cmdlet-referentie

### Configuration
- `Add-DevOpsConfig` - Nieuwe DevOps configuratie toevoegen
- `Get-DevOpsConfig` - Configuraties weergeven
- `Set-DevOpsConfig` - Actieve configuratie instellen
- `Update-DevOpsConfigPAT` - PAT bijwerken
- `Connect-AzureDevOps` - Authenticatie met Azure DevOps

### User Stories & Features
- `Get-UserStory` - User Story met taken en discussie ophalen
- `Find-UserStory` - User Stories zoeken op titel
- `Get-OpenUserStoriesByTag` - User Stories op tag filteren
- `Get-Feature` - Feature details ophalen
- `New-WorkItem` - Nieuw werk item aanmaken
- `Close-UserStory` - User Story afsluiten

### Tasks
- `Get-MySprintItems` - Mijn taken in huidige sprint
- `Get-WorkItem` - Werk item details ophalen
- `Add-WorkItem` - Task toevoegen
- `Close-Task` - Task afsluiten
- `Set-TaskRemainingHours` - Resterende uren bijwerken
- `Set-TaskSprintBoard` - Task status op board zetten

### Bugs
- `Close-Bug` - Bug afsluiten

### Sprint Management
- `Get-MySprintCapacity` - Sprint capaciteit weergeven
- `Set-MySprintCapacity` - Dagcapaciteit instellen
- `Add-SprintDaysOff` - Dagafmelding registreren
- `Add-WorkItemToSprint` - Item aan sprint toevoegen

### Pull Requests
- `Get-PullRequest` - PR ophalen
- `Set-PullRequestDescription` - PR-beschrijving bijwerken

### Werk Item Updates
- `Set-WorkItemState` - Status wijzigen
- `Set-WorkItemTitle` - Titel bijwerken
- `Set-WorkItemDescription` - Beschrijving bijwerken
- `Set-WorkItemTag` - Tags beheren

## Troubleshooting

### "No PAT found in active config"

```powershell
# Controleer actieve configuratie
Get-DevOpsConfig

# Voeg PAT toe
Update-DevOpsConfigPAT -Name "MYORG-MYPROJECT"
```

### "Config 'NAME' not found"

```powershell
# Alle beschikbare configuraties weergeven
Get-DevOpsConfig

# Juiste naam gebruiken met Set-DevOpsConfig
```

### Verbindingsfout

```powershell
# Azure CLI controleren
az --version
az devops organization list

# Opnieuw verbinden
Connect-AzureDevOps
```

### "Work item not found"

Zorg ervoor dat:
- Het werk item ID juist is
- Je toegang hebt tot dit project
- De juiste configuratie actief is

```powershell
# Huidige config controleren
Get-DevOpsConfig -Name $AzureDevOpsActiveConfig
```

## Contribueren

Dit project volgt Azure DevOps User Story richtlijnen. Voor meer informatie, zie [AI-USER-STORY-CONTEXT.md](src/AI-USER-STORY-CONTEXT.md).

## Licentie

MIT License - Zie LICENSE bestand voor details

## Support

Voor vragen of problemen:
1. Controleer deze documentatie
2. Raadpleeg de cmdlet help: `Get-Help Get-UserStory -Full`
3. Bekijk bestaande GitHub issues
4. Maak een nieuw issue aan met relevante details

## Handige commando's

```powershell
# Alle cmdlets weergeven
Get-Command -Module Devops

# Help voor specifieke cmdlet
Get-Help Get-UserStory -Full

# Voor uw huidige sprint items
Get-MySprintItems | Format-Table Id, Title, State

# Sprint samenvatting
$items = Get-MySprintItems
Write-Host "Total items: $($items.Count)"
Write-Host "Done: $($items | Where-Object State -eq 'Done' | Measure-Object).Count"
Write-Host "In Progress: $($items | Where-Object State -eq 'In Progress' | Measure-Object).Count"
Write-Host "To Do: $($items | Where-Object State -eq 'To Do' | Measure-Object).Count"
```

---

**Versie**: 1.0  
**Laatste update**: December 2024

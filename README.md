# HOW TO MAKE IT WORK - CZECH
- _gitHUB to gitLAB workflow mirroring by Maruch-MrSky_

## 1. vytvoř prázdný gitLAB projekt
(nebo klidně použij použitý, předchozí commity jsou zachované)

## 2. vygeneruj gitLAB Access Token
- gitLAB projekt -> Project Settings -> Access tokens -> Add New Token
   - Expiration date (alespoň do konce semestru)
   - Select a role (Maintainer)
   - Select scopes (nejlépe všechno nebo alespoň: _api, write_repository, write_registry_)
   - Create project access token
- zkopíruj si svůj nový Access Token

## 3. ulož token jako gitHUB Secret
- gitHUB repository -> Settings -> Secrets and variables -> Actions -> new repository secret
   - Name (ALLCAPS, místo mezery podtržítko)
   - Secret (ctrl+v zkopírovaný AccessToken z gitLABu)
   - Add Secret

## 4. vytvoř cestu pro tento soubor (.github/workflows/gitlab-mirror.yml)
- na úroveň složek ".git, .idea, src" vytvoř složku ".github" a do ní složku "workflows"
- do složky "workflows" ulož tento soubor (pokud commituješ mimo IDEU)
   - (pokud commituješ přes IDEU, tak v IDEĚ do workflows vytvoř nový soubor "gitlab-mirror.yml" a do něj zkopíruj obsah tohoto souboru)
- uprav tento soubor podle komentářů v kódu
- commitni a koukni na gitHUB commit (měla by u něj být zelená fajfka) a pak na gitLAB

### Chyby u mirroringu..
- "branch is protected" : GitLab Project -> Settings -> Repository -> Protected branches -> unprotect, nebo povol force push

# __________________________________________________

# HOW TO MAKE IT WORK - ENGLISH
- _gitHUB to gitLAB workflow mirroring by Maruch-MrSky_

## 1. create blank gitLAB projekt
(or use an existing one, previous commits will be preserved)
## 2. generate gitLAB Access Token
- gitLAB projekt -> Project Settings -> Access tokens -> Add New Token
   - Expiration date (at least until the end of the semester)
   - Select a role (Maintainer)
   - Select scopes (preferably all scopes or at least: _api, write_repository, write_registry_)
   - Create project access token
- copy your new Access Token

## 3. store the token as a gitHUB Secret
- gitHUB repository -> Settings -> Secrets and variables -> Actions -> new repository secret
   - Name (ALLCAPS, use underscore instead of space)
   - Secret (ctrl+v the copied AccessToken from gitLAB)
   - Add Secret

## 4. create the path for this file (.github/workflows/gitlab-mirror.yml)
- at the level of folders ".git, .idea, src" create a folder ".github" and inside it a folder "workflows"
- save this file into the workflows folder (if you commit outside IDE)
    - (if you commit via IDE, create a new file "gitlab-mirror.yml" in the workflows folder in the IDE and copy the content of this file into it)
- modify this file according to the comments in the code
- commit and check gitHUB commit (there should be a green checkmark) and gitLAB for new commit

### Trouble shooting mirriring..
- "branch is protected" : GitLab Project -> Settings -> Repository -> Protected branches -> unprotect, or allow for force push

# __________________________________________________

# ALL SHOULD BE WORKING, HAVE FUN COMMITTING

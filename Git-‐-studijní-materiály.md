## Základní git příkazdy 
- `git clone`
- `git fetch`
- `git branch`
- `git pull`
- `git push`

## Identifikace pro Git

### Ověření, jak je to nastaveno aktuálně
- `git config user.name`
- `git config user.email`

### Nastavení vaší identifikace pro commity na školních počítačích
- `git config user.name "Jméno Příjmení"`
- `git config user.email "váš registrační email do GitHubu"`

### Nastaveni vaší identifikace na domácích počítačích
- `git config --global user.name "Jméno Příjmení"`
- `git config --global user.email "váš registrační email do GitHubu"`

### Zrušení identifikace (pro všechny repa v počítači)
- `git config --global --unset user.name`
- `git config --global --unset user.email`

### Pokud vám tyto příkazy vypisují chybu zkuste
- `git config --global --replace-all user.name "Jméno Příjmení"`
- `git config --global --replace-all user.email "váš registrační email do GitHubu"`
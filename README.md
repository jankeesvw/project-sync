# project-sync

Zet elk kwartier alle issues en PR's (gesloten items met status Done) uit mijn repo's op het [Open source](https://github.com/users/jankeesvw/projects/2) project. Draait als GitHub Action met een classic PAT (`project`, `public_repo`) in het secret `PROJECT_TOKEN`. Het veld Activity is het aantal comments plus reacties, zodat je het board daarop kunt sorteren. Een reactie telt bij GitHub niet als update, daarom worden om 04:30 UTC alle open items opnieuw bijgewerkt. In diezelfde run gaan items die al een week in Done staan naar het archief. Voor een volledige sync start je de workflow handmatig met `all` aan.

In `skills/opensource` staat de `/opensource` skill waarmee ik de items in Todo en In Progress afwerk. Hij is gelinkt met `ln -s ~/Documents/github.com/jankeesvw/project-sync/skills/opensource ~/.claude/skills/opensource`.

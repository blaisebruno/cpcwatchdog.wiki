Instructions pour installer l’outil CPC Watchdog et extraire les « 1-clic CPC  » de vos comptes 

1. Copier ce [G sheet template](https://docs.google.com/spreadsheets/d/1OCoVSTERPbi9Zs-_OR6z50esQ0hAmkFbm_VND1gabAs/edit#gid=0) et renommez-le.

2. Installer le [script Google Ads](https://github.com/blaisebruno/cpcwatchdog/blob/main/GoogleAdsScript%201.0) sur le compte que vous voulez monitorer. 

3. Dans le script Google Ads, changez l’URL du Google Sheet (SPREADSHEET_URL) avec la vôtre.

4. Dans le script, régler le seuil d’extraction, par exemple: var CPC_THRESHOLD = 2.50   
   Attention, il faut mettre un point et non une virgule. Vous pourrez changer ce seuil ultérieurement.

5. Exécutez le script (confirmez les règles de sécurité la 1ère fois)

6. Réglez la fréquence d'exécution du script à 1 heure
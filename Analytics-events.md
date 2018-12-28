### This is the table of app's analytic events

| Screen | Event name | Fire when |
|--|---|----|
| First Launch Screen |
|  | Screen First Launch | New user launch the app (no seed phrase generated) |
|  | Button Create First Wallet - First Launch SC | Button 'Create First Wallet' tapped |
|  | Button Restore Multy - First Launch SC | Button 'Restore Multy'tapped |
| | | |
| Create Wallet Screen  | 
|  | Screen Create Wallet | Screen launched |
|  | Button Create Wallet - Create Wallet SC | Button 'Create' tapped |
|  | Button Chain Id - Create Wallet SC  | Button 'Chain' tapped |
|  | Button Fiat Id - Create Wallet SC | Button 'USD' tapped |
|  | Event Fiat Id $FIAT_IT Selected | User selected some fiat id |
|  | Button Cancel - Create Wallet SC | Button 'Cancel' or back tapped |
| | | |
| View Phrase Screen |
|  | Screen View Phrase | Screen launched |
|  | Button Close - View Phrase SC | Button back or 'Close' tapped |
|  | Button Repeat Seed - View Phrase SC | Button 'Repeat' tapped |
| | | |
| Restore Seed Screen |
|  | Screen Restore Seed | Screen launched |
|  | Button Cancel - Restore Seed SC | Button 'Cancel' or back tapped |
| | | |
| Success Restore Seed Screen |
|  | Screen Success Restore Seed | Screen launched |
|  | Button Cancel - Success Restore Seed SC | Button 'Cancel' or back tapped |
|  | Button Great - Success Restore Seed SC | Button 'Great' tapped |
|  | Event Seed Backuped | When user successfully backuped seed |
| | | |
| Fail Restore Seed Screen |
|  | Screen Fail Restore Seed | Screen launched |
|  | Button Cancel - Fail Restore Seed SC | Button 'Cancel' or back tapped |
|  | Button Try again - Fail Restore Seed SC | Button 'Try again' tapped |
|  | Event Seed Backup Failed | When user faild to backuped seed |
| | | |
| Main Screen |
|  | Screen Main | Screen launched |
|  | Button Close - Main SC | Button back tapped |
|  | Tab Main - Main SC | Tab 'Main' tapped |
|  | Tab Activity - Main SC | Tab 'Activity' tapped |
|  | Tab Activity - Main SC | Tab 'Activity' tapped |
|  | Tab Contacts - Main SC | Tab 'Contacts' tapped |
|  | Tab Settings - Main SC | Tab 'Settings' tapped |
|  | Button Fast Operations - Main SC | Button 'Fast operations' tapped |
|  | Button Create Wallet - Main SC | Button '+' tapped |
|  | Button Logo - Main SC | Logo of Multy tapped from the screen header |
|  | Pull Wallets - Main SC | User pull to refresh wallets list |
|  | Button Wallet Open - $CHAIN_ID - Main SC | Tap on any wallets, where $CHAIN_ID = id of the blockchain of the current wallet|
|  | Pull Wallets - Main SC | User pull to refresh wallets list |
|  | Button Backup Seed - Main SC | Tapped on 'backup seed' |
| | | |
| Activity Screen |
|  | Screen Activity | Screen launched |
|  | Button Close - Activity SC | Button back tapped |
| | | |
| Contacts Screen |
|  | Screen Contacts | Screen launched |
|  | Button Close - Contacts SC | Button back tapped |
| | | |
| Fast Operation Screen |
|  | Screen Fast Operation | Screen launched |
|  | Button Close - Fast Operation SC | Button back or 'x' tapped |
|  | Button Send - Fast Operation SC | Button 'Send' tapped |
|  | Button Receive - Fast Operation SC | Button 'Receive' tapped |
|  | Button NFC - Fast Operation SC | Button 'NFC' tapped |
|  | Button Scan - Fast Operation SC | Button 'Scan' tapped |
|  | Button Scan Got Permission - Fast Operation SC | Photo permission granted |
|  | Button Scan Denied Permission - Fast Operation SC | Photo permission granted denied |
| | | |
| QR Screen |
|  | Screen QR | Screen launched |
|  | Button Close - QR SC | Button back or 'Close' tapped |
| | | |
| Wallet Screen  | 
|  | Screen Wallet $CHAIN_ID | Screen launched, where $CHAIN_ID = id of the current blockchain |
|  | Button Close $CHAIN_ID - Wallet SC | Button 'Close' or back tapped |
|  | Button Settings $CHAIN_ID - Wallet SC | Button 'Settings' tapped |
|  | Button Crypto $CHAIN_ID - Wallet SC | Tapped on the crypto currency amount (12.2 BTC) |
|  | Button Fiat $CHAIN_ID - Wallet SC | Tapped on the fiat currency amount (10 232 $) |
|  | Button Address $CHAIN_ID - Wallet SC | Tapped on the address |
|  | Button Share $CHAIN_ID - Wallet SC | Tapped on the Share button |
|  | Shared with $CHAIN_ID $APP_NAME - Wallet SC | User choose some app to share address, where $APP_NAME selected app |
|  | Button All Addresses $CHAIN_ID - Wallet SC | Tapped on the 'All addresses' button |
|  | Button Send $CHAIN_ID - Wallet SC | Tapped on the 'Send' button |
|  | Button Receive $CHAIN_ID - Wallet SC | Tapped on the 'Receive' button |
|  | Button Exchange $CHAIN_ID - Wallet SC | Tapped on the 'Exchange' button |
|  | Pull Wallet $CHAIN_ID - Wallet SC | User pull to refresh transactions history list |
|  | Button Transaction $CHAIN_ID - Wallet SC | Tapped on some transaction from transactions list |
|  | Button Backup Seed - Wallet SC | Button 'Backup seed' tapped |
| | | |
| Wallet Addresses Screen  | 
|  | Screen Wallet Addresses $CHAIN_ID | Screen launched, where $CHAIN_ID = id of the current blockchain |
|  | Button Close $CHAIN_ID - Wallet Addresses SC | Button 'Close' or back tapped |
|  | Button Address $CHAIN_ID - Wallet Addresses SC | Address tapped |
| | | |
| Transaction Screen  | 
|  | Screen Transaction $CHAIN_ID State $STATE | Screen launched, where $CHAIN_ID = id of the current blockchain, $STATE=0-pending, $STATE=-1 -outgoing, $STATE=1 incoming |
|  | Button Close $CHAIN_ID - Transaction SC | Button 'Close' or back tapped |
|  | Button View $CHAIN_ID State $STATE - Transaction SC | Button 'View in Blockchain' tapped |
| | | |
| Wallet Settings Screen  | 
|  | Screen Wallet Settings $CHAIN_ID | Screen launched, where $CHAIN_ID = id of the current blockchain |
|  | Button Close $CHAIN_ID - Wallet Settings SC | Button 'Close' or back tapped |
|  | Button Rename $CHAIN_ID - Wallet Settings SC | Rename wallet tapped |
|  | Button Save $CHAIN_ID - Wallet Settings SC | Button 'save' tapped |
|  | Button Fiat $CHAIN_ID - Wallet Settings SC | Chose currency tapped |
|  | Button Show Key $CHAIN_ID - Wallet Settings SC | 'My Private Key' tapped |
|  | Button Delete $CHAIN_ID - Wallet Settings SC | 'Delete wallet' tapped |
|  | Event Wallet Deleted $CHAIN_ID - Wallet Settings SC | 'Yes' on delete confirm wallet tapped |
|  | Event Wallet Delete Canceled $CHAIN_ID - Wallet Settings SC | 'No' on delete confirm wallet tapped |
| | | |
| No Internet Screen |
|  | Screen No Internet | Screen launched |
|  | Button Close - No Internet SC | Button back or 'Close' tapped |
|  | Button Check - No Internet SC | Button 'Check connection' tapped |
| | | |
| Send To Screen |
|  | Screen Send To | Screen launched |
|  | Button Close - Send To SC | Button back or 'Close' tapped |
|  | Button Address Book - Send To SC | Button 'Address Book' tapped |
|  | Button Wireless Scan - Send To SC | Button 'Wireless Scan' tapped |
|  | Button Scan QR - Send To SC | Button 'Scan QR' tapped |
| | | |
| Send From Screen |
|  | Screen Send From | Screen launched |
|  | Button Close - Send From SC | Button back or 'Close' tapped |
|  | Button Wallet $CHAIN_ID - Send From SC | Any wallet to send tapped |
| | | |
| Transaction Fee Screen |
|  | Screen Transaction Fee $CHAIN_ID | Screen launched |
|  | Button Close - Transaction Fee $CHAIN_ID SC | Button back or 'Close' tapped |
|  | Button Very Fast - Transaction Fee $CHAIN_ID SC | Button 'Very fast' tapped |
|  | Button Fast - Transaction Fee $CHAIN_ID SC | Button 'Fast' tapped |
|  | Button Medium - Transaction Fee $CHAIN_ID SC | Button 'Medium' tapped |
|  | Button Slow - Transaction Fee $CHAIN_ID SC | Button 'Slow' tapped |
|  | Button Very Slow - Transaction Fee $CHAIN_ID SC | Button 'Very Slow' tapped |
|  | Button Custom - Transaction Fee $CHAIN_ID SC | Button 'Custom' tapped |
|  | Button Donation Enabled - Transaction Fee $CHAIN_ID SC | Donation was enabled or was no touched |
|  | Button Donation Disabled - Transaction Fee $CHAIN_ID SC | Donation was disabled |
|  | Button Custom Fee Setuped - Transaction Fee $CHAIN_ID SC | User changed custom fee amount |
|  | Button Custom Fee Canceled - Transaction Fee $CHAIN_ID SC | User canceled custom fee amount alert |
|  | Event Donation - Transaction Fee $CHAIN_ID SC | Donation was enabled or was no touched |
|  | Button Donation Changed - Transaction Fee $CHAIN_ID SC | User changed donation amount |
| | | |
| Send Amount Screen |
|  | Screen Send Amount $CHAIN_ID | Screen launched |
|  | Button Close - Send Amount $CHAIN_ID SC | Button back or 'Close' tapped |
|  | Button Fiat - Send Amount $CHAIN_ID SC | Button fiat tapped |
|  | Button Crypto - Send Amount $CHAIN_ID SC | Button crypto tapped |
|  | Button Switch - Send Amount $CHAIN_ID SC | Button switch between fiat crypto tapped |
|  | Button Pay for Commission Enabled - Send Amount $CHAIN_ID SC | Pay for commission was not touched or enabled by user |
|  | Button Pay for Commission Disabled - Send Amount $CHAIN_ID SC | Pay for commission was disabled by user |
|  | Button Pay Max - Send Amount $CHAIN_ID SC | Button 'Max' tapped |
| | | |
| Send Summary Screen |
|  | Screen Send Summary $CHAIN_ID | Screen launched |
|  | Button Close - Send Summary $CHAIN_ID SC | Button back or 'Close' tapped |
|  | Button Add Note - Send Summary $CHAIN_ID SC | Button back or 'Add Note' tapped |
| | | |
| Send Success Screen |
|  | Screen Send Success $CHAIN_ID | Screen launched |
|  | Button Close - Send Success $CHAIN_ID SC | Button back or 'Close' tapped |
| | | |
| Receive Screen |
|  | Screen Receive | Screen launched |
|  | Button Close - Receive SC | Button back or 'Close' tapped |
|  | Button Wallet - Receive $CHAIN_ID SC | Selected any wallet to receive |
| Receive Summary Screen |
|  | Screen Receive Summary $CHAIN_ID | Screen launched |
|  | Button Close - Receive Summary $CHAIN_ID SC | Button back or 'Close' tapped |
|  | Button QR - Receive Summary $CHAIN_ID SC | QR tapped |
|  | Button Address - Receive Summary $CHAIN_ID SC | Address tapped |
|  | Button Request Sum - Receive Summary $CHAIN_ID SC | Request Sum tapped |
|  | Button Change Wallet - Receive Summary $CHAIN_ID SC | Change Wallet tapped |
|  | Button Address Book - Receive Summary $CHAIN_ID SC | Address Book tapped |
|  | Button Wireless Scan - Receive Summary $CHAIN_ID SC | Wireless Scan tapped |
|  | Button More Options - Receive Summary $CHAIN_ID SC | More Options tapped |
|  | Shared with $APP_NAME - Receive Summary $CHAIN_ID SC| User choose some app to share address, where $APP_NAME selected 
|  | Event Money Received - Receive Summary $CHAIN_ID SC | User received incoming transaction |
| | | |
| Settings Screen |
|  | Screen Settings | Screen launched |
|  | Button Close - Settings SC | Button back or 'Close' tapped |
|  | Button Pushes Enabled - Settings SC | User enabled pushes |
|  | Button Pushes Disabled - Settings SC | User disabled pushes |
|  | Button Security Settings - Settings SC | Button 'Security Settings' tapped |
| | | |
| Security Settings Screen |
|  | Screen Security Settings | Screen launched |
|  | Button Close - Security Settings SC | Button back or 'Close' tapped |
|  | Button View Seed - Security Settings SC | Button 'View seed' tapped |
|  | Button Reset - Security Settings SC | Button 'Reset' tapped |
|  | Event Reset Complete - Security Settings SC | Button 'Yes' tapped in the reset alert |
|  | Event Reset Declined - Security Settings SC | Button 'No' tapped in the reset alert |
|  | Button Block Settings - Security Settings SC | Button 'Entrance Settings' tapped |
| | | |
| Block Settings Screen |
|  | Screen Block Settings | Screen launched |
|  | Button Close - Block Settings SC | Button back or 'Close' tapped |
|  | Button PIN Enabled - Block Settings SC | Switcher 'Pin' enabled |
|  | Button PIN Disabled - Block Settings SC | Switcher 'Pin' disabled |
|  | Event PIN Setuped - Block Settings SC | User setuped pin |
| | | |
| | Event Push Received $PUSH_ID | Fire when user receive push |
| | Event Open App By Push $PUSH_ID | Fire when user open the app from the push |
| | | |
| | | |
| Donations Events |
| Donation Alert |
|  | Screen_Donation_Alert_$FEATURE_ID | Screen launched, where feature id - id from feature list |
|  | Button_Close_$FEATURE_ID-Donation_Alert_SC | Alert closed or canceled |
|  | Button_Donate_$FEATURE_ID-Donation_Alert_SC | Button 'Donate' tapped |
| Send Donation Screen |
|  | Screen_Send_Donation_$FEATURE_ID | Screen launched, where feature id - id from feature list |
|  | Button_Send_Donate_$FEATURE_ID-Send_Donation_SC | Button 'Send' tapped |
| Donation Success Screen |
|  | Screen_Donation_Success_$FEATURE_ID | Screen launched, where feature id - id from feature list |
| | | |
| | | |
| Contact Events |
|  | Contact_Added | Fired when user added new contact |
|  | Contact_Deleted | Fired when user deleted contact |
|  | Address_Added | Fired when user added new address to contact |
|  | Address_Deleted | Fired when user deleted address from contact |
|  | Address_Selected | Fired when user select address to send transaction |
|  | Phone_Contacts_Opened | Fired when user opened iphone contacts via add new user in Contacts' screen |
| | | |
| | | |
| ForceTouch Events |
|  | Force_Scan_QR | Fired when user force touch to Scan QR |
|  | Force_Send_Transaction | Fired when user force touch to Send Transaction |
|  | Force_Magic_Send | Fired when user force touch to Magic Send |
|  | Force_Receive | Fired when user force touch to receive |
| | | |
| | | |
| MULTISIG ALL EVENTS |
| | | |
| Creation multiSig Screen |
|  | Screen_Create_Ms | Screen Launched |
|  | Number_Of_Tap | Fired when user tap to select owners/signatures count |
|  | Another_Blockchain_Tap | Fired when user tap blockchain |
|  | Linked_Wallet_Tap | Fired when user tap on linked wallet(the same with receive start screen) |
|  | Create_With_$SIGNSofOWNRES_Tap | Fired when user tap on create |
|  | Creating_Canceling | Fired when user cancel creating |
| | | |
| | | |
| Waiting Members Screen |
|  | Screen_Waiting_Members | Screen Launched |
|  | Button_Invite_Code | Fired when user tap on Invite code |
|  | Button_Pay_To_Start | Fired when user tap start |
| | | |
| | | |
| Waiting Members Settings Screen |
|  | Screen_Waiting_Members_Settings | Screen Launched |
|  | Creating_Canceling_By_Delete | Fired when user tap on delete |
|  | Button_Leave | Fired when user tap on leave |
| | | |
| | | |
| Join to MS Screen |
|  | Screen_Join_To_MS | Screen Launched |
|  | Qr_Code_Detected | Fired when user detect qr |
|  | Qr_Code_Validation_$Status | Fired after validation. Status success/fail |
|  | Paste_Qr_Code | Code pasted in text field and send on validation |
| | | |
| | | |
| Transaction Info Screen(update for ms) |
|  | Confirm_Action | Fired when user confirm transaction |
|  | Decline_Action | Fired when user decline transaction |
|  | Button_Copy | Fired when user tap on copy address |
|  | Button_Receive | Fired when user tap on receive |
|  | Button_Exchange | Fired when user tap on exchange |
| | | |
| | | |
| Exchange Screen|
|  | Exchange_Screen | Screen Launched |
|  | Exchange_Success_Changelly_$AssetNameFrom_$AssetNameTo | Fired in case of correct tx to deposit address (for exchange in Changelly)| 
|  | Exchange_Success_Quickex_$AssetNameFrom_$AssetNameTo | Fired in case of correct tx to deposit address (for exchange in Quickex)| 